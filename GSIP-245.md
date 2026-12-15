# GSIP 245 - Non-admin access to REST API catalog summary

## Overview

Allow workspace administrators to use the REST API for the workspaces they manage (phase 1), and to create new workspaces (phase 2). Optionally, allow read-only users to list workspaces, layers and layer groups, limited to a catalog summary (phase 3).

### Proposed By

Jody Garnett (GeoCat)

Gabriel Roldan (Camptocamp)

### Assigned to Release

This proposal is for GeoServer 3.1.0.

### State

- [x] Under Discussion
- [ ] In Progress
- [ ] Completed
- [ ] Rejected
- [ ] Deferred

### Motivation

Allow workspace administrators to use the REST API for their workspaces (presently the REST API is administrator only). This establishes workspace administrators as useful for automation, such as GeoCat Bridge publishing, no longer needing full administrator access.

A workspace administrator cannot be set up without a workspace to administer, so a full administrator must first create an empty workspace for them. Phase 2 lets a workspace administrator create their own workspace.

Aside: Non-admin read access to the REST catalog has existed twice, first by design and then by accident (see [Timeline heading](#timeline) below). Users relying on the accident report it as a regression ([GEOS-12321](https://osgeo-org.atlassian.net/browse/GEOS-12321)), and [geoserver#10189](https://github.com/geoserver/geoserver/pull/10189) proposes a parallel `/rest/metadata` API. The accident exposed full configuration, including store connection parameters, to anyone allowed a GET. This proposal instead defines what non-admin REST access shows.

## Proposal

* Phase 1: (`WORKSPACE_ADMIN` role inferred)  
  REST access for workspace administrators, limited to the workspaces they administer (GSIP 74).

* Phase 2: (`WORKSPACE_ADMIN` role hierarchy)  
  Workspace administrators create workspaces, and are granted `a` access to the new workspace.

* Phase 3: (`r` read-only users)  
  Catalog summary of data catalog contents, filtered by catalog `r` read access, advertised and enabled.

### Phase 1: Workspace administrators

A new built-in `WORKSPACE_ADMIN` role, configured on the role service alongside the administrator and group administrator roles:

```xml
<adminRoleName>ADMIN</adminRoleName>
<groupAdminRoleName>GROUP_ADMIN</groupAdminRoleName>
<workspaceAdminRoleName>WORKSPACE_ADMIN</workspaceAdminRoleName>
```

As with `ROLE_ADMINISTRATOR` and `ROLE_GROUP_ADMIN`, a user is given the system role `ROLE_WORKSPACE_ADMIN` when they log in if they have:

* the `WORKSPACE_ADMIN` role, or a role with `WORKSPACE_ADMIN` as a parent, or
* `a` access to any workspace (`ResourceAccessManager.isWorkspaceAdmin`), an inferred `WORKSPACE_ADMIN` role for existing GSIP 74 workspace administrators.

`rest.properties` grants REST endpoints to `ROLE_WORKSPACE_ADMIN`, and catalog security (GSIP 74) limits content to the workspaces they administer.

Changes for workspace administrators, regardless of the `rest.properties` rules:

* The `/rest` index and the welcome page list only endpoints the caller may `GET`.
* Workspace rename, delete and changing the default workspace are administrator only.
* `/rest/resource/workspaces/{ws}/**` is limited to workspaces they administer.
* Per-workspace service settings return 404 for a workspace they cannot administer.

The undocumented `/rest/index` alias is removed, as it returns the same page as `/rest`. It was added as a test convenience during the 2.12 Spring MVC migration and was never intended as an endpoint, or documented in the user guide or the REST API reference.

See [Examples](#examples) for `rest.properties` rules.

### Phase 2: Workspace creation

Users with a role extending `WORKSPACE_ADMIN` may create workspaces. The new workspace is administered by that role, using the existing role hierarchy.

Setting up a workspace administrator is now a user administration task: create a role extending `WORKSPACE_ADMIN` and assign it. No empty workspace is required.

* A user with `WORKSPACE_ADMIN` directly, and no role extending it, cannot create workspaces (403).
* A GSIP 74 workspace administrator, with no role extending `WORKSPACE_ADMIN`, uses an inferred role that grants them `a` access.
* A user with several such roles chooses one with `?adminRole=TEAM_A`.
* Built-in roles (`ADMIN`, `GROUP_ADMIN`, `WORKSPACE_ADMIN`, and the system roles `ROLE_AUTHENTICATED` and `ROLE_ANONYMOUS`) are never granted `a` access.
* Deleting or renaming a workspace already updates its data security rules (`SecuredResourceNameChangeListener`).

GeoCat Bridge republishes by deleting and recreating its workspace. Options:

* `WORKSPACE_ADMIN` may delete workspaces they administer, matching workspace creation. The web UI would be updated to match.
* Clients clear workspace contents (stores, styles and layer groups with `recurse=true`) instead of deleting the workspace, which phase 1 already allows.

### Phase 3: Catalog read summary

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

See [Examples](#examples) for `rest.properties` and GeoFence rules.

### Implementation

Phase 1:

* `workspaceAdminRoleName` added to the role service configuration, with `ROLE_WORKSPACE_ADMIN` given at login to users with that role or a role extending it, and inferred for users with `a` access to any workspace.
* `rest.properties` template includes the `ROLE_WORKSPACE_ADMIN` rules.
* From [#7803](https://github.com/geoserver/geoserver/pull/7803): secured resource store for `/rest/resource`; workspace rename, delete and changing the default are administrator only; per-workspace service settings return 404 for an unknown workspace.
* From [#10346](https://github.com/geoserver/geoserver/pull/10346): `/rest` index and welcome page filtered by `rest.properties`, `/rest/index` removed.

Phase 2:

* Workspace creation grants `a` access through the access manager; the default access manager adds a `layers.properties` rule.

Phase 3:

* `AdminRequestCallback` does not start an `AdminRequest` for `GET` and `HEAD` on data catalog endpoints.
* Summary is built under a placeholder `Request` with service `rest`, so access managers and `DisabledResourceFilter` apply.
* Summary is copied into a `CatalogSummary` and encoded with XStream, giving XML, JSON and HTML.

## Backwards Compatibility

* Existing `rest.properties` is unchanged by upgrade:
  * REST remains administrator only
  * Following upgrade notes, `ROLE_WORKSPACE_ADMIN` rules can then be manually added
* Phase 1:
  * existing GSIP 74 workspace administrators have an inferred `WORKSPACE_ADMIN` role from their `a` access, with no change to the role service.
  * the undocumented `/rest/index` alias is removed
* Phase 3: non-admin requests for store or resource configuration continue to return 404, as since 2.25.6.

## Security Considerations

Built-in roles, configured on the role service and mapped to system roles at login:

| Role service setting | Local role (release data) | System role |
|---|---|---|
| `adminRoleName` | `ADMIN` | `ROLE_ADMINISTRATOR` |
| `groupAdminRoleName` | `GROUP_ADMIN` | `ROLE_GROUP_ADMIN` |
| `workspaceAdminRoleName` (new) | `WORKSPACE_ADMIN` | `ROLE_WORKSPACE_ADMIN` |

Phase 1 has two checks:

* REST API access: `rest.properties` grants endpoints to the system role `ROLE_WORKSPACE_ADMIN`, given at login to users with `WORKSPACE_ADMIN`, a role extending it, or `a` access to any workspace.
* Catalog access: GSIP 74 limits content to the workspaces the user administers, from `a` rules or the configured access manager.

`ROLE_WORKSPACE_ADMIN` grants REST endpoints only, never workspace content: a user with `WORKSPACE_ADMIN` and no `a` access sees no workspaces.

Workspace rename, delete and changing the default workspace remain administrator only.

Phase 2 grants `a` access on a new workspace to the role (extending `WORKSPACE_ADMIN`, or inferred) used for creation. `WORKSPACE_ADMIN` and other built-in roles are never granted `a` access, so creating a workspace never gives it to every workspace administrator.

Phase 3 has two checks:

* REST API access: `rest.properties` controls access to each endpoint.
* Catalog read access: `layers.properties` or the configured access manager controls the content.
  * Catalog summary copies `name`, `title`, `abstract` and links, and does not return raw objects. No connection parameters, file paths, SQL views or security settings are included.

Note: Service security for OGC services (WMS, WFS, OGC API) is **not** applied: the number of services installed can change over time. Request based security checks (like GeoFence and ACL) are provided a `rest` placeholder, allowing rules to be explicitly provided for limited access to automation.

## Examples

Using the release data directory, data security `layers.properties`:

```
*.*.r=*
*.*.w=ADMIN,GROUP_ADMIN
tiger.*.r=TIGER_READER
sf.*.a=SF_ADMIN
mode=HIDE
```

### Phase 1 example

`rest.properties`, with `ROLE_ADMINISTRATOR` listed on each rule as the first matching rule applies:

```
/rest*;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN
/rest/workspaces*;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN
/rest/workspaces/*;GET,HEAD,PUT=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN
/rest/workspaces/*/*/**;GET,HEAD,POST,PUT,DELETE=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN
/rest/namespaces*;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN
/rest/namespaces/*;GET,HEAD,PUT=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN
/rest/layers*/**;GET,HEAD,PUT,DELETE=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN
/rest/styles*/**;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN
/rest/resource/workspaces/**;GET,HEAD,PUT,DELETE=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN
/rest/services/*/workspaces/**;GET,HEAD,PUT,DELETE=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN
/rest/fonts*/**;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN
/rest/crs*/**;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN
/**;GET,HEAD,OPTIONS=ROLE_ADMINISTRATOR
/**;POST,DELETE,PUT=ROLE_ADMINISTRATOR
```

`/rest*` matches `/rest`, `/rest.html`, `/rest.json` and `/rest.xml` (see [Format extensions](#format-extensions)).

Results for workspace administrators:

| Endpoint | Workspace administrator |
|----------|-------------------------|
| `/rest` | links to endpoints the caller may `GET` |
| `/rest/workspaces`, `/rest/namespaces` | workspaces they administer |
| `/rest/workspaces/{ws}` | read and `PUT`; rename, delete and changing the default are administrator only |
| `/rest/workspaces/{ws}/**` | full configuration, `POST`, `PUT`, `DELETE` |
| `/rest/layers/**` | layers in workspaces they administer |
| `/rest/styles/**` | read only |
| `/rest/resource/workspaces/{ws}/**` | read and write, limited to workspaces they administer |
| `/rest/services/*/workspaces/{ws}/**` | read and write |
| `/rest/services/*/settings` | administrator only |
| `/rest/fonts/**`, `/rest/crs/**` | read only |

Workspace administrator `sfadmin`, with role `SF_ADMIN` (`WORKSPACE_ADMIN` inferred from `a` access to `sf`):

* `/rest/workspaces`: `sf` only
* `/rest/workspaces/sf`: full configuration
* `/rest/workspaces/topp`: 404
* `POST /rest/workspaces`: 403

Logged-in user `reader`, with no roles:

* `/rest`: 403, as today

### Phase 2 example

Role service:

| Role | Parent |
|------|--------|
| `WORKSPACE_ADMIN` | |
| `TEAM_A` | `WORKSPACE_ADMIN` |
| `TEAM_B` | `WORKSPACE_ADMIN` |

Adding to the phase 1 `rest.properties`:

```
/rest/workspaces;POST=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN
```

User `alice`, with role `TEAM_A`:

* `POST /rest/workspaces` with `<workspace><name>sf2</name></workspace>`: 201
* Data security rule `sf2.*.a=TEAM_A` is added
* Other members of `TEAM_A` administer `sf2`; members of `TEAM_B` do not

Workspace administrator `sfadmin`, with no role extending `WORKSPACE_ADMIN`:

* `POST /rest/workspaces` with `<workspace><name>sf2</name></workspace>`: 201
* Data security rule `sf2.*.a=SF_ADMIN` is added

### Phase 3 example

Using a `CATALOG_READER` role for users allowed the catalog summary, such as a cataloguing or monitoring service.

`rest.properties`, adding before the phase 1 rules, with `ROLE_ADMINISTRATOR` and `ROLE_WORKSPACE_ADMIN` listed on each rule:

```
/rest*;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN,CATALOG_READER
/rest/workspaces*;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN,CATALOG_READER
/rest/workspaces/*;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN,CATALOG_READER
/rest/workspaces/*/layers*;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN,CATALOG_READER
/rest/workspaces/*/layers/*;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN,CATALOG_READER
/rest/workspaces/*/layergroups*;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN,CATALOG_READER
/rest/workspaces/*/layergroups/*;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN,CATALOG_READER
/rest/layers*;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN,CATALOG_READER
/rest/layers/*;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN,CATALOG_READER
/rest/layergroups*;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN,CATALOG_READER
/rest/layergroups/*;GET,HEAD=ROLE_ADMINISTRATOR,ROLE_WORKSPACE_ADMIN,CATALOG_READER
```

User `reader`, with role `CATALOG_READER`:

* `/rest`: links to `layergroups`, `layers` and `workspaces`
* `/rest/workspaces`: `ne`, `nurc`, `sf` and `topp` (but not `tiger`)
* `/rest/layers`: `ne`, `nurc`, `sf` and `topp` (but not `tiger`)
* `/rest/layergroups`: `spearfish`, `tasmania` and `tiger-ny`, as in WMS GetCapabilities for `reader`
* `/rest/workspaces/ne/layergroups`: `world`
* `/rest/workspaces/sf/datastores`: 404

Logged-in user without `CATALOG_READER`:

* `/rest`: 403, as today

Workspace administrator `sfadmin`:

* `/rest/workspaces/topp`: summary only
* `/rest/workspaces/topp/datastores`: 404

GeoFence rules for the `rest` service, in place of `layers.properties`:

| Priority | Role | Service | Request | Workspace | Layer | Access |
|----------|------|---------|---------|-----------|-------|--------|
| 1 | `TIGER_READER` | `rest` | `*` | `tiger` | `*` | `ALLOW` |
| 2 | `*` | `rest` | `*` | `tiger` | `*` | `DENY` |
| 3 | `*` | `rest` | `*` | `*` | `*` | `ALLOW` |

GeoFence admin rule for the workspace administrator:

| Priority | Role | Workspace | Access |
|----------|------|-----------|--------|
| 1 | `SF_ADMIN` | `sf` | `ADMIN` |

## Alternatives Considered

* **`rest.properties` rules for each workspace administrator role**:  
  each role, and each workspace, needs its own rules; untested configuration is easy to get wrong.
* **`security/rest.workspaceadmin.properties`** ([#7803](https://github.com/geoserver/geoserver/pull/7803)):  
  a second rules file, alongside `rest.properties`, granting endpoints to any user with `a` access to a workspace, checked on each request. Enabled by default, so workspace administrators gain REST access on upgrade.  
  
  This proposal instead infers a `ROLE_WORKSPACE_ADMIN` role once at login, granted endpoints in `rest.properties` alone. Existing installs keep their `rest.properties` on upgrade, so REST access stays opt-in.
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

* [GEOS-11421](https://osgeo-org.atlassian.net/browse/GEOS-11421) Match webui workspace admin functionality in the REST API ([#7803](https://github.com/geoserver/geoserver/pull/7803))
* [GEOS-12325](https://osgeo-org.atlassian.net/browse/GEOS-12325) Workspace admin access to REST API ([#10346](https://github.com/geoserver/geoserver/pull/10346))
* [GEOS-3698](https://osgeo-org.atlassian.net/browse/GEOS-3698) REST security, `rest.properties` (2.0.1)
* [GEOS-8275](https://osgeo-org.atlassian.net/browse/GEOS-8275) Migrate from Restlet to Spring-MVC
* [GEOS-11696](https://osgeo-org.atlassian.net/browse/GEOS-11696) AdminRequestCallback not loaded due to spring bean name conflict
* [GEOS-12310](https://osgeo-org.atlassian.net/browse/GEOS-12310) Add catalog-permission-aware read-only REST metadata endpoints
* [GEOS-12321](https://osgeo-org.atlassian.net/browse/GEOS-12321) regression report
* [Developer forum](https://discourse.osgeo.org/t/should-read-only-users-be-able-to-discover-layers-through-the-existing-rest-api/156236)
* User forum: [151833](https://discourse.osgeo.org/t/anon-get-to-rest-workspaces-json-for-instance-returns-empty-collections-from-2-27/151833), [153288](https://discourse.osgeo.org/t/rest-api-returns-404-for-non-admin-users-on-workspace-layer-endpoints-since-2-25-6/153288)

Prototypes:

* [[GEOS-11421] Match webui workspace admin functionality in the REST API](https://github.com/geoserver/geoserver/pull/7803)
* [[GEOS-12325] Workspace admin access to REST API](https://github.com/geoserver/geoserver/pull/10346)

## Format extensions

Every REST endpoint is available with and without a format extension: `/rest/styles`, `/rest/styles.json`, `/rest/styles.xml`, and `/rest/styles.html`.

`rest.properties` uses ant-style pattern matching on the request URL, removing only trailing slashes, so a rule must match an endpoint **both with and without an extension**.

Two rules:
```
/rest/styles=ROLE_WORKSPACE_ADMIN
/rest/styles.*=ROLE_WORKSPACE_ADMIN
```

Combined into one (`*` includes the `.` separator):
```
/rest/styles*=ROLE_WORKSPACE_ADMIN
```

Including individual styles, three rules:
```
/rest/styles=ROLE_WORKSPACE_ADMIN
/rest/styles.*=ROLE_WORKSPACE_ADMIN
/rest/styles/*=ROLE_WORKSPACE_ADMIN
```

Combined into two:
```
/rest/styles*=ROLE_WORKSPACE_ADMIN
/rest/styles/*=ROLE_WORKSPACE_ADMIN
```

Or even one (as `**` can match empty path, and also any deeper paths):
```
/rest/styles*/**=ROLE_WORKSPACE_ADMIN
```

Gotcha: Take care that a prefix does not match another endpoint: `/rest/layer*` also matches `/rest/layergroups`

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
