# GSIP 206 - Promote GeoPackage WFS and WMS output formats to an extension

## Overview

The http://www.geopackage.org standard is now a popular data format, and GeoPackage data source has been included with GeoServer as a data source for some time. The community GeoPackage module provides a number of GeoPackage output formats two of which we would now like to make available as an extension.

### Proposed By

Jody Garnett (GeoCat)

### Assigned to Release

This proposal is for GeoServer 2.21-RC.

### State

* [ ] Under Discussion
* [ ] In Progress
* [x] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

GeoCat customers have asked that this functionality be included in our GeoServer Enterprise distribution. To respect the community process this product is limit our support to GeoServer core and extensions.

## Proposal

The GeoPackage community module has a number of output formats to be included in `gs-geopkg-output-plugin` extension:

* WFS: Migrate org.geoserver.geopkg.GeoPackageGetFeatureOutputFormat to gs-wfs module org.geoserver.wfs.geopackage package.

* WMS: Migrate org.geoserver.geopkg.GeoPackageGetMapOutputFormat.java to gs-wms module org.geoserver.wms.geopackage package.

To migrate to core:

* [GeoPkgDataStoreFactoryInitializer.java](https://github.com/geoserver/geoserver/blob/main/src/community/geopkg/src/main/java/org/geoserver/geopkg/GeoPkgDataStoreFactoryInitializer.java) this should of been done previously as part of adding datastore support

Recommend renaming the community download to `gs-geopkg-wps-plugin`.

### Backwards Compatibility

No backwards compatibility issues anticipated.

## Feedback

* Rename proposal to reflect moving functionality rather than promoting community module to extension
* Request for assistance supporting gs-wps module
* Request wfs and wms output format be isolated into their own extension, rather than merged into core

## Voting

Project Steering Committee:

* Alessio Fabiani: +1
* Andrea Aime: +1
* Ian Turton:
* Jody Garnett: +1
* Jukka Rahkonen: +1
* Kevin Smith:
* Simone Giannecchini: +0
* Torben Barsballe: +1
* Nuno Oliveira: +0

## Links

* https://www.geopackage.org
* https://www.geopackage.org/extensions.html
* GeoTools / GeoServer PMC meeting - 2021-12-07
* [GEOS-10351](https://osgeo-org.atlassian.net/browse/GEOS-10351)

  Addressed https://github.com/geoserver/geoserver/pull/5588

* [GEOT-7011](https://osgeo-org.atlassian.net/browse/GEOT-7011) GeoPackage WKB and contents min/max axis order issue
  
  Addressed https://github.com/geotools/geotools/pull/3740

* [GEOS-8793](https://osgeo-org.atlassian.net/browse/GEOS-8793) WFS 1.1.0/2.0.0 GeoPackage/CSV wrong Coordinate Order
  
  Covered by GEOT-7011 (WFS) and GEOS-10351 (WMS) above