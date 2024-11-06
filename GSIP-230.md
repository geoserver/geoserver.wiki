# GSIP 230 OGCAPI Features Extension

## Overview

This proposal recommends the OGCAPI Features community module to graduate to extension status.

### Proposed By

Andrea, Gabe, and Jody.

### Assigned to Release

This proposal is for GeoServer 2.27.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

With the [OGC API Features](https://ogcapi.ogc.org/features/) standard approved, and the recent availability of [CQL2](https://www.ogc.org/publications/standard/cql2/) the web service is now suitable for general use.

## Proposal

### Extension status requirements

The developers guide lists [several requirements](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html#id2) for community modules graduating to an extension:

1. The module has at least a “handful” of users

   * [x] GeoCat has included this community module in GeoCat Map and GeoCat Live products.

2. The module has a designated and active maintainer
   
   * [ ] Andrea
   * [ ] Jody is willing to act in this capacity
   * [ ] Gabe
   
   The communication burden of a new categories of services will be intensive during the transition to OGCAPI services. The functionality of this module, and the integration of OGCAPI services with the GeoServer codebase, should be a goal for all GeoServer developers.

3. The module is considered “stable” by the majority of the PSC.
   
   * [x] [OGC API Features](https://ogcapi.ogc.org/features/) is approved.
   * [x] [CQL2](https://www.ogc.org/publications/standard/cql2/) is now approved
   * [ ] The ogcapi-core has several deep integrations with spring-framework that may be vulnerable to change. This is a caution to be aware of and acknowledge.

4. The module maintains 40% test coverage
   
   * [ ] ogcapi-core coverage: TBD
   * [ ] ogcapi-features coverage: TBD

5. The module has no IP violations
   
   * [ ] ogcapi-core reuses under a hundred lines of spring-framework code, correctly attributed via Apache License.
   * [x] ogcapi-features

6. The module has a page in the user manual
   
   * [x] [OGC API - Features](https://docs.geoserver.org/latest/en/user/community/ogc-api/features/index.html)


7. The maintainer has signed the GeoServer Contributor Agreement
   
   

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
* Peter Smythe: 

## Links

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/GSIP-1234-discussion-tt5135281.html)
* [Pull Request 123](https://github.com/geoserver/geoserver/pull/123)
* [GeoTools / GeoServer Meeting 2019-03-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2019-03-02-tt5142734.html)