# GSIP 206 - Promote GeoPackage community module to core gs-wfs, gs-wms and gs-wps modules

## Overview

The http://www.geopackage.org standard is now a popular data format, and GeoPackage data source has been included with GeoServer as a data source for some time.

The community GeoPackage module provides a number of GeoPackage output formats which we would now like to include in GeoServer.

### Proposed By

Jody Garnett (GeoCat)

### Assigned to Release

This proposal is for GeoServer 2.21-RC.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

GeoCat customers have asked that this functionality be included in our GeoServer Enterprise distribution. To respect the community process this product is limit our support to GeoServer core and extensions.

## Proposal

The GeoPackage community module has a number of output formats.

Ready to be included:

* WFS: Migrate org.geoserver.geopkg.GeoPackageGetFeatureOutputFormat to gs-wfs module org.geoserver.wfs.response package.

* WMS: Migrate org.geoserver.geopkg.GeoPackageGetMapOutputFormat.java to gs-wms module org.geoserver.wms.geopackage package.

  This functionality now respects max rendering time, allowing it to be included in gs-wms module.

* [GeoPkg.java](https://github.com/geoserver/geoserver/blob/main/src/community/geopkg/src/main/java/org/geoserver/geopkg/GeoPkg.java) utility class migrate to gs-wfs (as gs-wps core depends on gs-wfs)
* [GeoPkgDataStoreFactoryInitializer.java](https://github.com/geoserver/geoserver/blob/main/src/community/geopkg/src/main/java/org/geoserver/geopkg/GeoPkgDataStoreFactoryInitializer.java) migrate to core (should of been done previously as part of datastore support)

Tentative:

* WPS: Migrate org.geoserver.geopkg.wps package to gs-wps module.
  
  This implementation is unusual with a single *complex* parameter, defined as a large [GeoPackageProcessRequest.java](https://github.com/geotools/geotools/blob/main/modules/plugin/geopkg/src/main/java/org/geotools/geopkg/wps/GeoPackageProcessRequest.java) data structure in geotools (with its own [gpkg.xsd](https://github.com/geotools/geotools/blob/main/modules/plugin/geopkg/src/main/resources/org/geotools/geopkg/wps/xml/gpkg.xsd) schema).

  Provides support for geopackage extensions (that include additional information in the generated geopackage), including some extensions that are not yet formalized as part of the standard.

  See backwards compatibility note below on handling of geopackage standard extensions (GenerlizedTables, PortrayalExtensions, SemanticAnnotations).

We are also aware of:

* Importer does not yet support the use of GeoPackage
* WPS-Download contains a simple single-layer GeoPackage

### Backwards Compatibility

The WPS output format supports a number of experimental GeoPackage extensions where the standard is not yet established. This functionality at the very least needs be documented with a subject to change warning, or held back as a community module.

* [GenerlizedTables](https://gitlab.com/imagemattersllc/ogc-tb-16-gpkg/-/blob/master/extensions/32-generalized-tables.adoc)

  OGC indicates this was worked on in OGC Testbed-16, last changed 11 months ago. Unclear on future development / completion.

* [PortrayalExtensions](https://gitlab.com/imagemattersllc/ogc-tb-16-gpkg/-/blob/master/extensions/5-portrayal.adoc) / Styling and Symbology Extension
  
  Participation in a number of testbed activities, unclear on future development / completion.

* [SemanticAnnotations](https://gitlab.com/imagemattersllc/ogc-tb-16-gpkg/-/blob/master/extensions/13-semantic-annotations.adoc)

  Testbed-15 and Testbed-16, once again unclear on plans for further development / completion.

Because of the design of GeoPackageProcessRequest as a single complex attribute this "request" will advertise the above options, unless it is broken up into smaller optional parameters.

## Feedback

* Rename proposal to reflect moving functionality rather than promoting community module to extension
* Request for assistance supporting gs-wps module

## Voting

Project Steering Committee:

* Alessio Fabiani:
* Andrea Aime: +1
* Ian Turton:
* Jody Garnett: +1
* Jukka Rahkonen: +1
* Kevin Smith:
* Simone Giannecchini:
* Torben Barsballe: +1
* Nuno Oliveira:

## Links

* https://www.geopackage.org
* https://www.geopackage.org/extensions.html
* GeoTools / GeoServer PMC meeting - 2021-12-07
* https://github.com/geocat/geoserver/tree/gsip-206