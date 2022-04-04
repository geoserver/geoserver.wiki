# GSIP 311 - Promote csw-iso to extension

## Overview

The CSW-ISO module provides support for ISO MEtadata Profile in the geoserver CSW extension. It was split off as a community module from the general CSW extension as to keep the implementation for the ISO metadata profile separate from the csw core functionality and the more basic DC metadata profile. At that time CSW-ISO profile implementation was still rather experimental and needed quite a bit of work to make it ready for production.  In the meantime, CSW-ISO is in production with several users. It serves as one the essential modules (together with gs-metadata) to effectively use geoserver as the main storer and deliverer of CSW metadata that complies with the INSPIRE specifications. Part of the usual workflow is to transfer the metadata periodically from geoserver to a geonetwork server, allowing to use geonetwork as public service but keep the metadata close to the data. This works well.

### Proposed By

Niels Charlier

### Assigned to Release

This proposal is for GeoServer 2.21.0

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

The ISO metadata profile is required for INSPIRE-complying CSW services. If it is properly supported, geoserver is more attractive to government departments that need this. It has shown to be effectively used in production for INSPIRE-complying services. 

## Proposal

The GeoServer module contains the full functionality of the plugin, implementing the GWC ``WMTSExtension`` extension point to enrich the capabilities document and serve the extra requests.

Actions needed for graduation:

* Moving the module from community to extension in the build system.
* Cleaning up eventual QA failures
* Updating the website template to make the extension available.
* Updating the pom.xml contact information.
* Updating documentation location, remove eventual warnings related to community status.

### Extension status requirements

The developers guide lists [several requirements](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html#id2) for community modules graduating to an extension:

1. The module has at least a “handful” of users

   * [x] It is used by several (separate) department of the Flemish Government in Belgium, and a few German local governments use or are interested in using it.

2. The module has a designated and active maintainer

   * [x] Niels Charlier is willing to act in this capacity.

3. The module is considered “stable” by the majority of the PSC

   * [ ] Waiting for discussion

4. The module maintains 40% test coverage

   * [X] Module has 56% % test coverage according (jaccocco report)

5. The module has no IP violations

   * [x] Module was mostly written by Niels Charlier for Boundless

6. The module has a page in the user manual

   * [x] [It does indeed](https://docs.geoserver.org/stable/en/user/community/csw-iso)

7. The maintainer has signed the GeoServer Contributor Agreement

   * [x] OSGeo CLA signed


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

