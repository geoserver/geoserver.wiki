# GSIP 215 - Drop Java 8

## Overview

Remove Java 8 build and documentation references.

### Proposed By

Jody Garnett (GeoCat)

### Assigned to Release

This proposal is for GeoServer 2.23.0 (although could be ready in time for GeoServer 2.22.0 if voting is quick).

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

While Java 8 LTS support remains available until 2026, many of the components we depend on, and Jakarta migration, require that we move on to Java 11 LTS.

## Proposal

Remove Java 8 from build system, specially error prone 8 configuration.

Documentation can also be updated with installation and production considerations reference Java 8. This also allows the native JAI / native ImageIO sections to be removed as they use the Java 8 plug-in system which was removed in Java 9.  The developers guide can also be updated (rewritten to more generally talk about Java LTS release support).

When setting up build jobs for new branch only Java 11 will be needed.

### Backwards Compatibility

This change has the effect of dropping backwards compatibility with Java 8.

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani:
* Andrea Aime:
* Ian Turton:
* Jody Garnett: +1 
* Jukka Rahkonen:
* Kevin Smith:
* Simone Giannecchini:
* Torben Barsballe:
* Nuno Oliveira:

## Links

* https://github.com/geoserver/geoserver/pull/6137
* https://osgeo-org.atlassian.net/browse/GEOS-10638
* https://sourceforge.net/p/geoserver/mailman/message/37700439/
