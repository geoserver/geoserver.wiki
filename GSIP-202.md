# GSIP 202 - Welcome Page Layout

## Overview

### Proposed By

Jody Garnett (GeoCat), Michel Gabriël (GeoCat)

### Assigned to Release

This proposal is for GeoServer 2.20.

### State

* [ ] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

The addition of ogcapi-services is a good opportunity to update the layout with to make use of the service title and abstract information and present the services cleanly by workspace.

## Proposal

The proposal is presented visually on sketch cloud for your feedback:

* Pending

The proposal looks at the experience of end-user (not logged in).

Highlights:

1. Freemarker template for welcome page layout

2. Headings for the main service categories
  
   - Maps: Use wms title and abstract, provide links to WMS and ogc-api-maps (when available)
   - Features: Use wfs title and abstract, provide links to WMS and ogc-api-features (when available)
   - Coverage: Use wcs title and abstract, provide links to WCS and ...
   - Tiles: Use wmts title and abstract, provide links to WMTS, TMS, and ogc-api-tiles (when available)
   - Process: use wps title and abstract, provide links to WPS, ogc-api-process (when available)

3. Welcome page for each workspace, some ability to navigate required.

4. Headings are only shown for enabled services
  
   * If we turn off global services none will be listed on the global welcome page.
   * Welcome page for a workspace only the services activated for that workspace.

5. Default `welcome` template customized in data directory, and per workspace (just like for ogc-api-services or GetFeatureInfo).

Discussion:

* Handling of clients like "layer preview", "demo page", "seeder":
  * Consider listing ``Layer Preview`` alongside the other services?
  * Consider linking to demo pages like ``WCS Builder`` along side the other services?
* How much visual integration with ogc-api service html landing pages?
  * Is each ogc-api service a standalone page and presentation, or do we want breadcrumbs? 

### Backwards Compatibility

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

## Links

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/GSIP-1234-discussion-tt5135281.html)
* [Pull Request 123](https://github.com/geoserver/geoserver/pull/123)
* [GeoTools / GeoServer Meeting 2019-03-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2019-03-02-tt5142734.html)
