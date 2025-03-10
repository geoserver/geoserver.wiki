# GSIP 232- Promote data_dir catalog loader to core 

## Overview


### Proposed By


### Assigned to Release


### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

The module provides common functionality already supported by GDAL and also available in QGIS via dedicated plugins.

## Proposal

Actions needed for graduation:

* Moving the module code from community to core
* Moving community documentation to configuration section
* Adding a note to update instructions

### Extension status requirements

The developers guide lists [several requirements](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html#id2) for community modules graduating to an extension:

1. The module has at least a “handful” of users

   * [x] Startup performance is important to everyone

2. The module has a designated and active maintainer

   * [ ] n/a - functionality is moving to core

3. The module is considered “stable” by the majority of the PSC

   * [ ] Module scope is stable, however QA and public feedback would be appreciated.

4. The module maintains 40% test coverage

   * [ ] Not sure

5. The module has no IP violations

   * [ ] The code was developed by Gabe from core

6. The module has a page in the user manual

   * [x] [DataDirectory Catalog Loader](https://docs.geoserver.org/main/en/user/community/datadir-catalog-loader/index.html) 

7. The maintainer has signed the GeoServer Contributor Agreement

   * [x] OSGeo CLA signed

Finally, while not on the checklist, the module passes the QA checks.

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

https://osgeo-org.atlassian.net/browse/GEOS-1234