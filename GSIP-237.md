# GSIP 237 - Update OpenAPI (Swagger) specs

## Overview

### Proposed By

Lyes & Peter Smythe

### Assigned to Release

This proposal is for GeoServer 3 (or possibly 2.28.2).

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

The [REST — GeoServer 2.28.0 User Manual](https://docs.geoserver.org/main/en/user/rest/index.html#api) (OpenAPI/Swagger spec) is unmaintained, outdated and inaccurate.

## Proposal

Use an AI agent to compare the hand crafted Swagger specs from 2017 to the actual code and make automated changes to [REST — GeoServer 2.28.0 User Manual](https://docs.geoserver.org/main/en/user/rest/index.html#api).

Once we have the OpenAPI specs polished up, we can test them for generating a client.

Back-annotate the code from the updated spec and then add a workflow to generate the specs from the code, comparing against our improvement, and finally use that in place of the static specs that we currently have.

### Annotation details

[Please contribute your ideas here]

### Backwards Compatibility

This is purely updating the documentation, not intending to change any functionality at all.

For GeoServer 3, we intend to implement a /v1/ endpoint, to cater for future versions (/v2/ etc). See https://github.com/geoserver/geoserver/wiki/GSIP-226#backwards-compatibility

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
* Peter Smythe: +1

## Links

* [Discourse Discussion](https://discourse.osgeo.org/t/gsip-237-update-openapi-swagger-specs/150800)
* [Initial Discussion](https://discourse.osgeo.org/t/geoserver-api/149870/7)
* ~[Pull Request 123](https://github.com/geoserver/geoserver/pull/123)~
* ~[GeoTools / GeoServer Meeting 2019-03-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2019-03-02-tt5142734.html)~