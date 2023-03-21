# GSIP 217 - Sibling repository for GeoServer ACL project

## Overview

### Proposed By

Gabriel Roldan (Camptocamp)

### Assigned to Release

This proposal is for GeoServer 2.24.x, with backport of the plugin community module to 2.23.x

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

With the rejection of [GSIP 216 - GeoFence 4.0.x](GSIP-216), came the counter-proposal to fork GeoFence.

This seemed like a good way to move forward and hence we're making this proposal.

The fork is ready, and is to be distributed as a standalone application, separate from GeoServer.

The project scope is narrower than GeoFence's, and focuses on a standalone
application that can be used by both GeoServer and GeoServer Cloud, as an authorization provider
based on the same Rule concepts as GeoFence, but without any authentication provider capability.

Hence the project is called GeoServer ACL (as in Access Control List).

## Proposal

* To create a new GitHub repository under the GeoSever GitHub organization, called `geoserver-acl`, with Gabriel Roldan as one of the administrators among the GeoServer PSC members themselves.
* To create a GeoServer Community Module for a plugin that integrates GeoServer with the GeoServer ACL service.
* For the PSC to assist in allowing the `geoserver/geoserver-acl` project to publish maven artifacts to Nexus, so that its libraries can be used by the GeoServer plugin.
* To transfer ownership of the new GeoServer ACL project to OsGeo, via a [Software Grant and Corporate Contributor License Agreement](https://www.osgeo.org/resources/corporate-contributor-license/), as it was previously done for the GeoServer Cloud project as of [GSIP 201 - Cloud Native GeoServer Project Donation](GSIP-201).

### Backwards Compatibility

Backwards Compatibility is not a concern since this is a new project and a new community module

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

* [GSIP-216](GSIP-216)
* [Current location for geoserver-acl](https://github.com/groldan/geoserver-acl)
