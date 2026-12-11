# GSIP 245 - Non-admin access to REST API catalog summary

## Overview

Allow `rest.properties` to be configured for workspace administrators to navigate the REST API to the workspaces they manage (phase 1). Optionally, allow read-only users to list workspaces, layers and layer groups, limited to a catalog summary (phase 2).

PRs:

* [ ] [[GEOS-12325] Workspace admin access to REST API](https://github.com/geoserver/geoserver/pull/10346)

### Proposed By

Jody Garnett (GeoCat)

### Assigned to Release

This proposal is for GeoServer 3.1.0.

### State

- [x] Under Discussion
- [ ] In Progress
- [ ] Completed
- [ ] Rejected
- [ ] Deferred

### Motivation

Allow workspace administrators to navigate to their workspace through the REST API (presently `/rest` and `/rest/workspaces` are administrator only). This helps establish workspace administrators as useful for automation, no longer needing full administrator access.

Aside: Non-admin read access to the REST catalog has existed twice, first by design and then by accident (see [Timeline heading](#timeline) below). Users relying on the accident report it as a regression ([GEOS-12321](https://osgeo-org.atlassian.net/browse/GEOS-12321)), and [geoserver#10189](https://github.com/geoserver/geoserver/pull/10189) proposes a parallel `/rest/metadata` API. The accident exposed full configuration, including store connection parameters, to anyone allowed a GET. This proposal instead defines what non-admin REST access shows.

## Proposal

* Phase 1: (`a` workspace administrators)  
  Sees full configuration of their workspaces, filtered by workspace `a` admin access (GSIP 74), as today.

* Phase 2: (`r` read-only users)  
  Catalog summary of data catalog contents, filtered by catalog `r` read access, advertised and enabled.
  
Access remains opt-in through `rest.properties`.

### Phase 1: Workspace administrators

GSIP 74 already limits REST to the workspaces the caller can administer. Phase 1 documents the `rest.properties` rules that let logged-in users reach `/rest` and `/rest/workspaces`, and changes `/rest` to list only endpoints the caller may `GET`.

| Endpoint | Workspace administrator | Other logged-in users |
|----------|-------------------------|-----------------------|
| `/rest` | links to endpoints the caller may `GET` | same |
| `/rest/workspaces` | workspaces they administer | empty |
| `/rest/workspaces/{ws}/**` | full configuration, `POST`, `PUT`, `DELETE` | 404 |

Example using the release data directory.

`rest.properties` (first match wins):

```
/rest;GET,HEAD=ROLE_AUTHENTICATED
/rest.*;GET,HEAD=ROLE_AUTHENTICATED
/rest/workspaces;GET,HEAD=ROLE_AUTHENTICATED
/rest/workspaces.*;GET,HEAD=ROLE_AUTHENTICATED
/rest/workspaces/**;GET,HEAD,POST,PUT,DELETE=ROLE_AUTHENTICATED
/**;GET,HEAD,OPTIONS=ROLE_ADMINISTRATOR
/**;POST,DELETE,PUT=ROLE_ADMINISTRATOR
```

Data security, `layers.properties`:

```
*.*.r=*
*.*.w=ADMIN,GROUP_ADMIN
tiger.*.r=TIGER_READER
sf.*.a=SF_ADMIN
mode=HIDE
```

Workspace administrator `sfadmin`, with role `SF_ADMIN`:

* `/rest/workspaces`: `sf` only
* `/rest/workspaces/sf`: full configuration
* `/rest/workspaces/topp`: 404

Logged-in user `reader`, with no roles:

* `/rest/workspaces`: empty
* `/rest/workspaces/sf`: 404

### Phase 2: Catalog read summary

Read-only users receive a summary of what they can read. Workspace administrators continue to receive full configuration for their workspaces, checked per object.

| Endpoint | Summary |
|----------|---------|
| `/rest/workspaces`, `/rest/workspaces/{ws}` | `name`, `href`, links to `layers` and `layergroups` |
| `/rest/layers`, `/rest/workspaces/{ws}/layers` | `name`, `href` |
| `/rest/layers/{layer}`, `/rest/workspaces/{ws}/layers/{layer}` | `name`, `title`, `abstract` |
| `/rest/layergroups`, `/rest/workspaces/{ws}/layergroups` | `name`, `href` |
| `/rest/layergroups/{lg}`, `/rest/workspaces/{ws}/layergroups/{lg}` | `name`, `title`, `abstract` |

* Summary is `GET` and `HEAD` only.
* Layers and layer groups that are not advertised, or not enabled, are listed only for workspace administrators.
* Summary is built using a placeholder `rest` service request. Request driven security checks (GeoFence and ACL) see service `rest`, and will require rules be defined to allow summary access.

Example, adding to the phase 1 rules.

`rest.properties`:

```
/rest/layers;GET,HEAD=ROLE_AUTHENTICATED
/rest/layers.*;GET,HEAD=ROLE_AUTHENTICATED
/rest/layers/*;GET,HEAD=ROLE_AUTHENTICATED
/rest/layergroups;GET,HEAD=ROLE_AUTHENTICATED
/rest/layergroups.*;GET,HEAD=ROLE_AUTHENTICATED
/rest/layergroups/*;GET,HEAD=ROLE_AUTHENTICATED
```

Built-in: data security `layers.properties`, as in phase 1.

Logged-in user `reader`, with no roles:

* `/rest`: links to `layergroups`, `layers` and `workspaces`
* `/rest/workspaces`: `ne`, `nurc`, `sf` and `topp` (but not `tiger`)
* `/rest/layers`: `ne`, `nurc`, `sf` and `topp` (but not `tiger`)
* `/rest/layergroups`: `spearfish`, `tasmania` and `tiger-ny`, as in WMS GetCapabilities for `reader`
* `/rest/workspaces/ne/layergroups`: `world`
* `/rest/workspaces/sf/datastores`: 404

Workspace administrator `sfadmin`:

* `/rest/workspaces/topp`: summary only
* `/rest/workspaces/topp/datastores`: 404

Extension: GeoFence rules for the `rest` service, in place of `layers.properties`:

| Priority | Role | Service | Request | Workspace | Layer | Access |
|----------|------|---------|---------|-----------|-------|--------|
| 1 | `TIGER_READER` | `rest` | `*` | `tiger` | `*` | `ALLOW` |
| 2 | `*` | `rest` | `*` | `tiger` | `*` | `DENY` |
| 3 | `*` | `rest` | `*` | `*` | `*` | `ALLOW` |

GeoFence admin rule for the workspace administrator:

| Priority | Role | Workspace | Access |
|----------|------|-----------|--------|
| 1 | `SF_ADMIN` | `sf` | `ADMIN` |

### Implementation

Phase 1:

* `/rest` lists only endpoints the caller may `GET`, according to `rest.properties`.
* Documentation of the workspace administrator `rest.properties` example.

Phase 2:

* `AdminRequestCallback` does not start an `AdminRequest` for `GET` and `HEAD` on data catalog endpoints.
* Summary is built under a placeholder `Request` with service `rest`, so access managers and `DisabledResourceFilter` apply.
* Summary is copied into a `CatalogSummary` and encoded with XStream, giving XML, JSON and HTML.

## Backwards Compatibility

* Default `rest.properties` is unchanged: REST remains administrator only.
* Non-admin requests for store or resource configuration continue to return 404, as since 2.25.6.
* The undocumented `/rest/index` alias, an unintended side effect of the Spring MVC migration, is removed.

## Security Considerations

Phase 1 adds no new access: GSIP 74 already limits REST to administered workspaces, and `/rest` lists only endpoints the caller may access.

Phase 2 has two checks:

* REST API access: `rest.properties` controls access to each endpoint.
* Catalog read access: `layers.properties` or the configured access manager controls the content.
  * Catalog summary copies `name`, `title`, `abstract` and links, and does not return raw objects. No connection parameters, file paths, SQL views or security settings are included.

Note: Service security for OGC services (WMS, WFS, OGC API) is **not** applied: the number of services installed can change over time. Request based security checks (like GeoFence and ACL) are provided a `rest` placeholder, allowing rules to be explicitly provided for limited access to automation.

## Alternatives Considered

* **Restore 2.12 - 2.25.5 behaviour**:  
  exposes store connection parameters and SQL views.
* **`/rest/metadata` API** ([geoserver#10189](https://github.com/geoserver/geoserver/pull/10189)):  
  duplicates existing endpoints with different rules.
* **OGC API Records or CSW**:  
  better for public workspace discovery and can be explored separately, but does not let workspace administrators navigate REST.
* **`mode=CHALLENGE`**:  
  lists every workspace whether readable or not, and protected layers appear in OGC capabilities.

## Voting

Project Steering Committee:

* Alessio Fabiani:
* Andrea Aime:
* Ian Turton:
* Jody Garnett:
* Jukka Rahkonen:
* Kevin Smith:
* Nuno Oliveira:
* Peter Smythe:
* Simone Giannecchini:
* Torben Barsballe:

## Links

* [[GEOS-11421] Match webui workspace admin functionality in the REST API - #7803
](https://github.com/geoserver/geoserver/pull/7803)
* [GEOS-3698](https://osgeo-org.atlassian.net/browse/GEOS-3698) REST security, `rest.properties` (2.0.1)
* [GEOS-8275](https://osgeo-org.atlassian.net/browse/GEOS-8275) Migrate from Restlet to Spring-MVC
* [GEOS-11696](https://osgeo-org.atlassian.net/browse/GEOS-11696) AdminRequestCallback not loaded due to spring bean name conflict
* [GEOS-12310](https://osgeo-org.atlassian.net/browse/GEOS-12310) Add catalog-permission-aware read-only REST metadata endpoints
* [GEOS-12321](https://osgeo-org.atlassian.net/browse/GEOS-12321) regression report
* [Developer forum](https://discourse.osgeo.org/t/should-read-only-users-be-able-to-discover-layers-through-the-existing-rest-api/156236)
* User forum: [151833](https://discourse.osgeo.org/t/anon-get-to-rest-workspaces-json-for-instance-returns-empty-collections-from-2-27/151833), [153288](https://discourse.osgeo.org/t/rest-api-returns-404-for-non-admin-users-on-workspace-layer-endpoints-since-2-25-6/153288)

## Timeline

Timeline of security changes to `rest` api, provided by Andrea Aime:

* 2.0.1: [GEOS-3698](https://osgeo-org.atlassian.net/browse/GEOS-3698) closed open REST GET access, which exposed store connection parameters, and introduced `rest.properties`. A GET rule for a non-admin role listed the workspaces and layers it could read, filtered by layer security as in OGC services.
* 2.2: [GSIP 74](GSIP-74) introduced workspace administrators. REST requests became an `AdminRequest`, so the secured catalog shows only what the caller can administer. The [upgrade notes](https://github.com/geoserver/geoserver/commit/37f3bfd0283) said non-admin REST access stopped working on purpose; they were [removed](https://github.com/geoserver/geoserver/commit/e47148cbf5a) in a 2015 documentation reorganization.
* 2.12: the [move to Spring MVC](REST-API-Refresh) gave the REST `AdminRequestCallback` bean the same name as the Wicket one, which silently replaced it, opening REST GET to read access again.
* 2.25.6, 2.26.3, 2.27.0: [GEOS-11696](https://osgeo-org.atlassian.net/browse/GEOS-11696) fixed the bean name conflict, restoring GSIP 74 behaviour.

| Release | Non-admin REST read access |
|---------|----------------------------|
| 2.0.1 - 2.1.x | by design, but rule reordering made it unreliable |
| 2.2 - 2.11 (Restlet) | blocked on purpose |
| 2.12 - 2.25.5, 2.26.2 | open again by accident |
| 2.25.6, 2.26.3, 2.27.0 onward | accident fixed |


There is also a stalled PR from Gabriel Roldan:

* https://github.com/geoserver/geoserver/pull/7803