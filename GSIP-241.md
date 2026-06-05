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

GeoWebCache caches tiles by layer, zoom level, and tile coordinates. This works correctly for public data, but breaks when GeoServer's security system applies per-user content restrictions — specifically when a `ResourceAccessManager` injects CQL filters, geometry masks, or attribute limitations.

In that scenario two users with different access rules request the same tile. GWC serves both from the same cached tile, potentially delivering restricted content to the wrong user. This is a data leak. The existing ["Enable Data Security"](https://docs.geoserver.org/main/en/user/geowebcache/webadmin/defaults/#enable-data-security) option does not address it: today that option only prevents access to layers the user cannot see at all; it does nothing for layers whose content is partially restricted per user.

## Proposal

The fix partitions the tile cache by the effective security restrictions of the requesting user. A fingerprint is computed from the `AccessLimits` returned by the `ResourceAccessManager` and added to the GWC cache key as an additional parameter dimension (`ACCESS_LIMITS_KEY`). Two users with identical restrictions share tiles; users with different restrictions get separate caches.

The fingerprint is derived from the actual restrictions, not from identity or role. The cache therefore scales with the number of distinct access configurations, not the number of users. For users with no restrictions the additional logic is a no-op, the new key will not be added among the parameter filters.

The feature activates on all tile layers when the global "Enable Data Security" option is on. It handles all restriction types produced by ResourceAccessManager implementations: CQL filters, geometry masks, attribute restrictions, and coverage parameters. Layer groups are supported by iterating constituent layers and composing their restrictions into a single fingerprint. Unknown restriction types (custom read parameter for rasters) from other `ResourceAccessManager` implementations cause a request failure with a descriptive error rather than a silently wrong cache key; a plugin mechanism allows third-party implementations to contribute serializers for custom types.

The system should always be coupled with disk quota to purge stale tilesets (see reasoning later).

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
    TileLayer->>TileLayer: read key from SecurityKeyHolder
    TileLayer->>GWC: parameters + ACCESS_LIMITS_KEY
    GWC-->>Client: cached tile (or generate + cache)
    Dispatcher->>Callback: finished()
    Callback->>Callback: clear SecurityKeyHolder
```

### Security key composition

`AccessLimitsKeyBuilder` will serialize the `AccessLimits` returned by the ResourceAccessManager into a compact JSON string used as the `ACCESS_LIMITS_KEY` value. The builder will walk the class hierarchy most-specific-first and include only semantically significant fields (those covered by `equals()`):

| `AccessLimits` type | Fields included |
|---|---|
| `DataAccessLimits` | `readFilter` (normalized ECQL, see below) |
| `VectorAccessLimits` | `readAttributes` (sorted property names), `clipVectorFilter`, `intersectVectorFilter` (CRS code + normalized WKT) |
| `CoverageAccessLimits` | `rasterFilter` (CRS code + normalized WKT), `params` (GeneralParameterValue[] with per-type serializers, see Extensibility) |

For layer groups the value will be a JSON array — one object per constituent layer in composition order, each with a `"layer"` field holding the qualified layer name.

Filters will be normalized before serialization to reduce cache fragmentation: constant folding, double-negation elimination, comparison operand canonicalization (`13 < x` → `x > 13`), IN-list value sort, and AND/OR operand sort by class name then ECQL representation.

**Example key** (vector layer with a CQL filter and a clip geometry):
```json
{"readFilter":"population > 10000","clipVectorFilter":"EPSG:4326:POLYGON ((-10 40, 10 40, 10 60, -10 60, -10 40))"}
```

### From key string to parameter filters ID

GWC uses `ParametersUtils.getId(parameterMap)` to derive a `parametersId` (SHA-1 of the full parameter map, URL-encoded). `SecurityParameterFilter` will register `ACCESS_LIMITS_KEY` as a valid tile dimension, so GWC will include it in this hash alongside any other parameter filters (e.g. `STYLES`, `ELEVATION`).

The raw `ACCESS_LIMITS_KEY` value will be stored in `parameters-<id>.properties` next to the tile data for human inspection. To read it: copy the value, unescape `\n` and `\=` (Java Properties encoding), paste into a JSON formatter.

Tiles cached without `ACCESS_LIMITS_KEY` (unrestricted access) will use the same `parametersId` path as today — no migration needed.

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

- Tile seeding cannot pre-warm the cache for restricted users, because we cannot predict what security key will be formed (a ResourceAccessManager can use every information available in its context to decide about security rules, that includes not just the user, but also the current request, the HTTP headers, and more). 
- When security rules change, stale tile sets accumulate until evicted by disk quota. 
The disk quota mechanism is simple and effective tool to remove the unused tiles under pressure.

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

`SecurityConfigurationChangeEvent` carries the set of affected `LayerInfo` instances (null meaning all layers). GWC's `SecurityCacheInvalidator` implements `SecurityCacheInvalidationListener` and is registered with all `SecurityCacheInvalidationSource` beans at startup. On notification, it calls `StorageBroker.getCachedParameters()` for the affected layers, filters entries carrying `ACCESS_LIMITS_KEY`, and deletes them.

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

When "Enable Data Security" is on, existing tile caches built without the `ACCESS_LIMITS_KEY` parameter remain in place and continue to be served to users with no restrictions. Users with content-affecting restrictions will experience cache misses after the upgrade until their restricted tile sets accumulate. Operators should be aware of this cold-cache period and may choose to truncate existing caches before enabling the feature on production instances.

No changes are required for existing `ResourceAccessManager` implementations (unless the proactive tile cleaning described above gets implemented, the conditions for it to work are met, and the ResourceAccessManager implementation has enough information to leverage it).

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani:
* Andrea Aime:
* Ian Turton:
* Jody Garnett:
* Jukka Rahkonen:
* Kevin Smith:
* Simone Giannecchini:
* Torben Barsballe:
* Nuno Oliveira:
* Peter Smythe:

## Links

* [Email Discussion]()
* [Pull Request]()
