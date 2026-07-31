# GSIP 241 - GeoWebCache Security-Aware Tile Caching

## Overview

### Proposed By

Andrea Aime

### Assigned to Release

3.0.1

TBD

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

GeoWebCache caches tiles by layer, zoom level, and tile coordinates. This works correctly for public data, but breaks when GeoServer's security system applies per-user content restrictions — in particular when a `ResourceAccessManager` injects CQL filters, geometry masks, or attribute limitations.

In that scenario two users with different access rules request the same tile. GWC serves both from the same cached tile, potentially delivering restricted content to the wrong user. This is a data leak. The existing ["Enable Data Security"](https://docs.geoserver.org/main/en/user/geowebcache/webadmin/defaults/#enable-data-security) option does not address it: today that option only prevents access to layers the user cannot see at all; it does nothing for layers whose content is partially restricted per user.

## Proposal

We compute a fingerprint from the `AccessLimits` returned by the `ResourceAccessManager` and add it to the GWC cache key as an extra parameter dimension (`ACCESS_LIMITS_KEY`). Users with identical restrictions share tiles; users with different restrictions get separate tile caches.

The fingerprint captures what users can actually see, not who they are: the cache scales with the number of distinct access configurations, not the number of users. Users with no restrictions skip all the extra logic — the key is not added at all.

RAMs can also set `securityTags` on `AccessLimits` — string identifiers for the security entities (GeoFence rule IDs, company names, roles...) that determined the restrictions. This enables targeted invalidation: when a rule changes, only tiles tagged with that rule ID are dropped, not the entire security-keyed cache for the layer. When tags are set at role or group granularity, cache sharing is unaffected; finer granularity (e.g. per-user) further partitions cache entries — an intentional trade-off for precise invalidation.

When "Enable Data Security" is on, the feature automatically activates on all tile layers. It handles all restriction types: CQL filters, geometry masks, attribute restrictions, and coverage parameters. Layer groups are supported by iterating constituent layers and composing their restrictions into a single fingerprint. Unknown restriction types cause a request failure with a descriptive error rather than a silently wrong cache key; a plugin mechanism allows third-party implementations to contribute serializers for custom types.

**The system must always be coupled with disk quota** to purge stale tilesets (see reasoning later).

### Request flow

```mermaid
sequenceDiagram
    participant Client
    participant Dispatcher
    participant Callback as SecurityKeyDispatcherCallback
    participant RAM as ResourceAccessManager
    participant TileLayer as GeoServerTileLayer
    participant GWC

    Client->>Dispatcher: tile request
    Dispatcher->>Callback: operationDispatched()
    Callback->>RAM: getAccessLimits(user, layer)
    RAM-->>Callback: AccessLimits (or null)
    Callback->>Callback: compute ACCESS_LIMITS_KEY fingerprint
    note over Callback: stored in SecurityKeyHolder thread-local
    Dispatcher->>TileLayer: getModifiableParameters()
    TileLayer->>TileLayer: strip any client-supplied ACCESS_LIMITS_KEY / SECURITY_TAGS_KEY
    TileLayer->>TileLayer: read key from SecurityKeyHolder
    TileLayer->>GWC: sanitised parameters + ACCESS_LIMITS_KEY [+ SECURITY_TAGS_KEY]
    GWC-->>Client: cached tile (or generate + cache)
    Dispatcher->>Callback: finished()
    Callback->>Callback: clear SecurityKeyHolder
```

### Security key composition

`AccessLimitsKeyBuilder` serializes the `AccessLimits` returned by the ResourceAccessManager into a compact JSON string used as the `ACCESS_LIMITS_KEY` value. The builder walks the class hierarchy most-specific-first, including only the fields covered by `equals()`:

| `AccessLimits` type | Fields included in `ACCESS_LIMITS_KEY` |
|---|---|
| `DataAccessLimits` | `readFilter` (normalized ECQL, see below) |
| `VectorAccessLimits` | `readAttributes` (sorted property names), `clipVectorFilter`, `intersectVectorFilter` (CRS code + normalized WKT) |
| `CoverageAccessLimits` | `rasterFilter` (CRS code + normalized WKT), `params` (GeneralParameterValue[] with per-type serializers, see Extensibility) |

For layer groups the value will be a JSON array — one object per constituent layer in composition order, each with a `"layer"` field holding the qualified layer name.

`AccessLimits` has a new mutable `Set<String> securityTags` field, null by default. RAMs set it to identify the security entities that determined the restrictions — a GeoFence rule ID (`"geofence:rule:42"`), a company (`"company:acme"`), a role, whatever makes sense. The tags are stored as a separate `SECURITY_TAGS_KEY` parameter (comma-separated sorted string), keeping `ACCESS_LIMITS_KEY` a pure content fingerprint. `SECURITY_TAGS_KEY` is only injected alongside `ACCESS_LIMITS_KEY` — there is no point tagging tiles that had no restrictions. For layer groups the composite tag set is the union across all constituent layers. Both parameter names are public string constants on `SecurityParameterFilter` and must never change — doing so would orphan all existing caches. See the cache invalidation section below.

Filters will be normalized before serialization to reduce cache fragmentation: constant folding, double-negation elimination, comparison operand canonicalization (`13 < x` → `x > 13`), IN-list value sort, and AND/OR operand sort by class name then ECQL representation.

**Example key** (vector layer with a CQL filter and a clip geometry):
```json
{"readFilter":"population > 10000","clipVectorFilter":"EPSG:4326:POLYGON ((-10 40, 10 40, 10 60, -10 60, -10 40))"}
```

### From key string to parameter filters ID

GWC uses `ParametersUtils.getId(parameterMap)` to derive a `parametersId` (SHA-1 of the full parameter map, URL-encoded). `SecurityParameterFilter` registers both `ACCESS_LIMITS_KEY` and `SECURITY_TAGS_KEY` as valid tile dimensions so GWC includes them in this hash alongside any other parameter filters (e.g. `STYLES`, `ELEVATION`).

The raw `ACCESS_LIMITS_KEY` value is stored in `parameters-<id>.properties` next to the tile data for human inspection. To read it: copy the value, unescape `\n` and `\=` (Java Properties encoding), paste into a JSON formatter.

Tiles cached without `ACCESS_LIMITS_KEY` (unrestricted access) use the same `parametersId` path as today — no migration needed.

### Extensibility

`CoverageAccessLimits` carries a `GeneralParameterValue[]` array whose types depend on the raster reader in use. Built-in serializers cover the types used by GeoServer's bundled readers. For custom types, a Spring bean can be contributed:

```java
public interface ParameterValueKeySerializer<T extends GeneralParameterValue> {
    Class<T> getValueType();
    /** Must return equal strings for equal tile content, different strings otherwise. */
    String toKey(T value);
}
```

Any unrecognised `GeneralParameterValue` type that is not explicitly marked as ignorable causes the request to fail with a descriptive error — wrong configuration produces visible failures rather than silent data leaks.

### Known limitations

- Tile seeding runs under administrator credentials, which typically have no restrictions. No `ACCESS_LIMITS_KEY` is injected, seeded tiles land in the unrestricted cache, and restricted users always get cache misses. Pre-warming the cache for restricted access configurations is not possible.
- Cache invalidation requires scanning all `parameters-<id>.properties` files for the affected layer — one file read or object GET per distinct cached parameter combination. For deployments with many users and per-user geometry restrictions this scan can be slow. The cost is paid only on security configuration changes, not on tile requests; a shorter disk quota TTL limits accumulation.
- When two users have identical effective restrictions but different `securityTags` they receive separate cache entries. It is to be noted that this is a low-probability scenario, requiring a RAM that assigns distinct tags to users whose restrictions happen to be identical (e.g. duplicate GeoFence rules with the same filter content). Tiles are always correct; only cache efficiency is affected. RAMs can mitigate by tagging at the right granularity — role name rather than rule ID for role-scoped rules.
- When security rules change, stale tile sets accumulate until evicted by disk quota. RAMs that populate `securityTags` on `AccessLimits` and implement `SecurityCacheInvalidationSource` can drive targeted invalidation — dropping only tiles shaped by the changed rule or entity — without a full cache flush. RAMs that do not implement this remain dependent on disk quota for cleanup.

---

## Security-driven cache invalidation (design only)

When security rules change, stale tile sets accumulate until evicted by disk quota. For deployments that need faster cleanup, security systems can actively drive explicit cache invalidation by implementing the following SPI.

### Design

`SecurityCacheInvalidationSource` implementations register GWC as a listener at startup. They own their own change-detection mechanism — polling, Hibernate events, REST callbacks, or anything else — and call the listener when rules change:

```java
public interface SecurityCacheInvalidationSource {
    void register(SecurityCacheInvalidationListener listener);
}

public interface SecurityCacheInvalidationListener {
    void onSecurityConfigChange(SecurityConfigurationChangeEvent event);
}
```

`SecurityConfigurationChangeEvent` carries the affected `LayerInfo` set (null = all layers) and an optional `targetTag`. `SecurityCacheInvalidator` wires itself to all `SecurityCacheInvalidationSource` beans at startup. On notification it calls `StorageBroker.getCachedParameters()` for the affected layers. When `targetTag` is set, only entries whose `SECURITY_TAGS_KEY` contains that tag are deleted (plain comma-separated membership check, no JSON parsing); when null, all entries carrying `ACCESS_LIMITS_KEY` are dropped. So when a GeoFence rule changes, only the tiles tagged with that rule ID go — not the whole security cache for the layer.

The ResourceAccessManager provider should implement `SecurityCacheInvalidationSource` alongside the existing ResourceAccessManager. When a rule changes, determine scope from the rule's targeting — single layer, workspace enumeration, or full sweep — and call registered listeners. GeoFence is not required to implement this; disk quota handles orphan cleanup otherwise.

### Limited Applicability

This design works only in **fully live, user-driven environments** where all security configuration changes flow through the running GeoServer/GeoFence instance. It fails silently in common operational scenarios:

- **Environment promotion** — security rules edited in staging and promoted to production via database backup/restore produce no notifications. Stale tiles survive.
- **Direct rule storage manipulation** — bulk rule imports, SQL patches, migration scripts bypasses any event mechanism.
- **Building security rules from third party systems** — accessing a third party system (e.g. restful API) to build security restrictions is also a common case of not having a notification system for changes
- **Clustered deployments with per-node local disk cache** — each node runs its own `SecurityCacheInvalidator`. A notification received by one node does not propagate to others; tiles are invalidated on that node only. Deployments using a shared BlobStore (S3, Azure, NFS, GWC clustering) are not affected — invalidation by any node is immediately visible to all.

In these scenarios disk quota remains the sole cleanup mechanism, making explicit invalidation an unreliable additional layer rather than a replacement. Deployments with a hard SLA on stale tile expiry should combine explicit invalidation with a disk quota policy tuned to their acceptable staleness window.

---

### Backwards Compatibility

When "Enable Data Security" is turned on, existing tile caches built without `ACCESS_LIMITS_KEY` stay in place and keep working for unrestricted users. Users with content-affecting restrictions will see cache misses until their restricted tile sets warm up. It is to be noted that operators may want to truncate existing caches before enabling on production to avoid a prolonged cold-cache period.

Existing `ResourceAccessManager` implementations need no changes, unless they want to participate in proactive cache invalidation.

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani: +1
* Andrea Aime: +1
* Ian Turton: +1
* Jody Garnett:
* Jukka Rahkonen:
* Kevin Smith: +1
* Simone Giannecchini: +1
* Torben Barsballe: +1
* Nuno Oliveira: +1
* Peter Smythe: +1

## Links

* [Discussion](https://discourse.osgeo.org/t/gsip-241-geowebcache-security-aware-tiling/154006)

