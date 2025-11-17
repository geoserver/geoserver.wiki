# GSIP 236 - Lighten up GeoServer core modules

## Overview

Demote some functionality that has been part of GeoServer core for years to an extension.

### Proposed By

Andrea Aime

### Assigned to Release

This proposal is for GeoServer 3.0

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

User attention is moving to newer protocols and formats; start preparing GeoServer
by removing the less-used protocols and formats from the core, while keeping them available
as extensions. 

## Proposal

The proposal is to move the following existing modules, as they are, down to extension (module directory name within parentheses):

* KML (kml)
* WCS 1.0 (wcs1_0)
* WCS 1.1 (wcs1_1)

In addition, the following functionality should be split out to a separate module and made an extension:

* WFS 1.0 and 1.1, as a new wfs1_x module (the two protocols share a good amount of KVP/XML parsing, they are hard to separate further)
* GWC TMS support, as a new gwc_tms module
* GWC WMS-C support, as a new gwc_wms_c module
* Arcgrid support, as a new arcgrid extension
* Worldimage support, as a new worldimage extension

In terms of actions needed for all the new extension modules:

* Change the pom.xml parent to extension
* Update documentation, move it under extensions if making sense (e.g., KML) or mark the module in the documentation as extension (e.g. WCS, as both WPS and CSW, while being extensions, are listed under the "services" container)
* Update the 3.x download page template
* If necessary, update the CITE test machinery to include the new extension module, and update the data directories as needed (e.g. add the WFS/WCS extensions into the GeoServer war used for CITE testing)

For the new extension modules:

* Create the module descriptor
* Move any spring context bean related to the moved functionality in the module, as well as its code if necessary
* Make eventual core functionality pluggable or at least conditional on the module presence (e.g., GWC service availability check, GUI for TMS/WMS-C enabling)
* Write assembly descriptors for the module and make sure they work
* Make web/app depend on the new extension modules based on a maven profile

The WFS split will require a bit more work:
* Untangle the request/response wrapping so that it's pluggable (now it's hard coded in a single class)
* Move all the tests and the KVP/XML parsers to the new module


### Backwards Compatibility

While the functionality is preseved, the deployment will be backwards incompatible: adopters of GeoServer 3 that need any of the functionality moved in this GSIP will need to include the extensions in their deployment machinery.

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

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/GSIP-1234-discussion-tt5135281.html)
* [Pull Request 123](https://github.com/geoserver/geoserver/pull/123)
* [GeoTools / GeoServer Meeting 2019-03-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2019-03-02-tt5142734.html)
