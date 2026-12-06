# GSIP 245 - Non-admin access to REST API catalog summary

## Overview

Restore non-admin access to read-only users to REST API to list workspace and layers, limited to catalog summary: name, title, abstract and links.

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

Anonymous access to REST API was previously available:

* [GSIP 74 - Finer Grained Admin Security](GSIP-74) (GeoServer 2.2) introduced workspace administrators: REST requests are marked as an `AdminRequest`, so the secured catalog only shows workspaces, and the resources in them, that the caller can administer.

* When REST API [moved from Restlet to Spring MVC](REST-API-Refresh) `AdminRequestCallback` bean shared name with the Wicket `adminRequestCallback` bean, and was silently replaced. For eight years REST GET requests were filtered by catalog read access instead.

  Deployments came to rely on this, using `rest.properties` to allow non-admin authenticated or anonymous users to list workspaces:

  ```
  /rest/workspaces.*;GET=IS_AUTHENTICATED_ANONYMOUSLY
  /**;GET,HEAD,OPTIONS=ROLE_ADMINISTRATOR
  /**;POST,DELETE,PUT=ROLE_ADMINISTRATOR
  ```

* [GEOS-11696](https://osgeo-org.atlassian.net/jira/browse/GEOS-11696) fixed the bean name conflict, restoring GSIP 74 behaviour:

  | Release | `/rest/workspaces.json` (anonymous, `mode=HIDE`, `*.*.r=*`) |
  |---------|-------------------------------------------------------------|
  | 2.2 - 2.11 (Restlet) | `{"workspaces":""}` |
  | 2.12 - 2.25.5, 2.26.2 | readable workspaces listed |
  | 2.25.6, 2.26.3, 2.27.0 onward | `{"workspaces":""}`, or 404 for a single workspace |

  Presently only `mode=CHALLENGE`lists workspaces, because the secured catalog falls back to showing metadata.

  This was reported as a regression on the user forum ([151833](https://discourse.osgeo.org/t/anon-get-to-rest-workspaces-json-for-instance-returns-empty-collections-from-2-27/151833), [153288](https://discourse.osgeo.org/t/rest-api-returns-404-for-non-admin-users-on-workspace-layer-endpoints-since-2-25-6/153288)), discussed on the [developer forum](https://discourse.osgeo.org/t/should-read-only-users-be-able-to-discover-layers-through-the-existing-rest-api/156236), and prompted an additional `/rest/metadata` API in [geoserver#10189](https://github.com/geoserver/geoserver/pull/10189) ([GEOS-12310](https://osgeo-org.atlassian.net/browse/GEOS-12310)).

Rather than restore the accidental behaviour, providing full configuration to anyone allowed a GET, this proposal defines what read-only access to REST should show.

## Proposal

Split REST catalog access into two levels:

| Level | Content | Filtered by |
|-------|---------|-------------|
| Summary | `name`, `title`, `abstract`, `href` | catalog read access (layer security) |
| Configuration | full catalog object, and all `POST`, `PUT`, `DELETE` | workspace admin access (GSIP 74) |

#### Summary

`GET` and `HEAD` only:

| Endpoint | Summary |
|----------|---------|
| `/rest` | links to the endpoints the caller may GET, according to `rest.properties` |
| `/rest/workspaces` | `name`, `title`, `abstract`, `href` |
| `/rest/workspaces/{ws}` | `name`, `href`, links to `layers` and `layergroups` |
| `/rest/layers`, `/rest/workspaces/{ws}/layers` | `name`, `title`, `abstract`, `href` |
| `/rest/layergroups`, `/rest/workspaces/{ws}/layergroups` | `name`, `title`, `abstract`, `href` |
| `/rest/styles` | `name` (tentative not sure if this fits) |

Example `/rest/workspaces/sf/layers.json` for an anonymous user:

```json
{
  "layers": {
    "layer": [
      {
        "name": "sf:roads",
        "title": "Spearfish roads",
        "abstract": "Sample data from GRASS, line layer representing roads",
        "href": "http://localhost:8080/geoserver/rest/workspaces/sf/layers/roads.json"
      }
    ]
  }
}
```

The `styles` resource may be considered (only `name` is available). Stores, resources (feature types, coverages), and all other REST endpoints remain configuration, and are unchanged.

#### Configuration
A caller who can administer the workspace receives the full configuration from the same endpoints, as today.

### Implementation

Approach:

1. Summary endpoint `AdminRequestCallback` does not start an `AdminRequest` for `GET` and `HEAD` requests.
2. Summary is encoded with `XStream`, as `RestListWrapper` does today, so XML, JSON and HTML output follow REST API conventions.
3. Callers without workspace admin access receive the summary representation; callers with admin access receive the full representation.

### Security configuration

`rest.properties` continues to control who may call each endpoint. To allow anonymous users access to the catalog summary:

```
/rest;GET,HEAD=IS_AUTHENTICATED_ANONYMOUSLY
/rest.*;GET,HEAD=IS_AUTHENTICATED_ANONYMOUSLY
```

Workspace access for anonymous users:
```
/rest/workspaces;GET,HEAD=IS_AUTHENTICATED_ANONYMOUSLY
/rest/workspaces.*;GET,HEAD=IS_AUTHENTICATED_ANONYMOUSLY
/rest/workspaces/*;GET,HEAD=IS_AUTHENTICATED_ANONYMOUSLY
/rest/workspaces/*.*;GET,HEAD=IS_AUTHENTICATED_ANONYMOUSLY
```

Layers and layergroups for authenticated users
```
/rest/workspaces/*/layers;GET,HEAD=IS_AUTHENTICATED_ROLE
/rest/workspaces/*/layers.*;GET,HEAD=IS_AUTHENTICATED_ROLE
/rest/workspaces/*/layergroups;GET,HEAD=IS_AUTHENTICATED_ROLE
/rest/workspaces/*/layergroupss.*;GET,HEAD=IS_AUTHENTICATED_ROLE
/rest/layers;GET,HEAD=IS_AUTHENTICATED_ROLE
/rest/layers.*;GET,HEAD=IS_AUTHENTICATED_ROLE
/rest/layergroupss;GET,HEAD=IS_AUTHENTICATED_ANONYMOUSLY
/rest/layergroupss.*;GET,HEAD=IS_AUTHENTICATED_ROLE

```

Fallback:
```
/**;GET,HEAD,OPTIONS=ROLE_ADMINISTRATOR
/**;POST,DELETE,PUT=ROLE_ADMINISTRATOR
```

The catalog summary shows the same workspaces, layers and layergroups as WMS and WFS GetCapabilities for that user (respecting `HIDE`, `MIXED` and `CHALLENGE` catalog modes).

### Workspace administrators

A workspace administrator can now navigated from `/rest` to `/rest/workspaces` to their workspace. They can then access the full configuration of their workspaces, and can manage stores, resources and layers there. Other workspaces show only the summary.

## Backwards Compatibility

* The default `rest.properties` is unchanged: REST remains administrator only.
* Deployments relying on 2.12 - 2.25.5 behaviour regain workspace and layer listing, limited to the summary.  Clients that read store or resource configuration as a non-admin user will continue to receive 404, as they have since 2.25.6.
* Administrators and workspace administrators see no change.

Gotcha:

It appears `rest/index` may be an accident of the spring migration - can we drop this?
```
/rest/index;GET,HEAD=IS_AUTHENTICATED_ANONYMOUSLY
/rest/index.*;GET,HEAD=IS_AUTHENTICATED_ANONYMOUSLY
```

## Security Considerations

* Summary reveals no more than WMS and WFS GetCapabilities: names, titles and abstracts of layers the caller can read.
* By copying into a `CatalogSummary` object, no connection parameters, file paths, SQL views or security settings are included.
* Access is opt-in through `rest.properties`.

## Alternatives Considered

* **Restore 2.12 - 2.25.5 behaviour**, filtering all REST GET requests by read access: this approach exposes store connection parameters and SQL views to read-only users.
* **New `/rest/metadata` API** ([geoserver#10189](https://github.com/geoserver/geoserver/pull/10189)). Duplicates existing endpoints with different rules.
* **OGC API Records or CSW** for discovery: A good idea that can still be explored, allows discovery of workspaces links to their services. 
* **`mode=CHALLENGE`**. Works today, but changes as a side effect OGC service list protected layers the public cannot access.

## Questions

* Should the default `rest.properties` include the anonymous summary rules for new data directories?
* Should styles be included in the summary?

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

* [GEOS-11696](https://osgeo-org.atlassian.net/browse/GEOS-11696) - AdminRequestCallback not loaded due to spring bean name conflict
- [GEOS-8275](https://osgeo-org.atlassian.net/browse/GEOS-8275) Migrate from Reslet to Spring-MVC
  - [GEOS-11696](https://osgeo-org.atlassian.net/browse/GEOS-11696) AdminRequestCallback not loaded due to spring bean name conflict
  - [GEOS-12310](https://osgeo-org.atlassian.net/browse/GEOS-12310) Add catalog-permission-aware read-only REST metadata endpoints
* [Email Discussion](https://discourse.osgeo.org/t/should-read-only-users-be-able-to-discover-layers-through-the-existing-rest-api/156236)
  * [GEOS-12310](https://osgeo-org.atlassian.net/browse/GEOS-12310) - Add catalog-permission-aware read-only REST metadata endpoints
