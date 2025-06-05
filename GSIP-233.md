# GSIP 233 - Unsupported Extensions

## Overview

We have a category of community modules (included in the nightly build) which are stable in practical terms.
Publish these as "unsupported" use for "as-is" use.

### Proposed By

Jody

### Assigned to Release

This proposal is for GeoServer 2.28.0 release.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

On going point of friction.

## Proposal

1. Create We have a number of modules in community/pom.xml `release` profile short-listed to be compiled with nightly builds.
2. Follow GeoTools lead in creating "unsupported extensions", to be used "as-is".
3. Community module contact can ask share their work as "unsupported":

   * require: user guide documentation page
   * module status entry indicating unsupported
   * recommended: welcome page warning for administrator (perhaps one warning if any module status marked unsupported)
   * recommended: github workflow to run tests, configured to run without failing PRs

4. Modify release script to upload these to SF in an "unsupported" folder:
   
   ```
   GeoServer/2.28.0/extensions/geoserver-2.28.0-app-schema-plugin.zip
   GeoServer/2.28.0/extensions/...
   GeoServer/2.28.0/unsupported/geoserver-2.28.0-acl-plugin.zip
   GeoServer/2.28.0/unsupported/...
   GeoServer/2.28.0/geoserver-28.28.0-bin.zip
   GeoServer/2.28.0/geoserver-28.28.0-war.zip
   GeoServer/2.28.0/...
   ```
    
   benefit: provides a stable version number for geoserver docker and kartoza docker to use
     (allows docker image to be stable, even if it is downloading extensions on startup)

### Backwards Compatibility

* This is a new feature for GeoServer, so no backwards compatibility issue for the Application
* Nightly builds will continue to publish to "community" folder preserving compatibility for geoserver docker, and kartoza docker images.
* geoserver docker, and kartoza docker images can be updated to take advantage of new release location

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani:
* Andrea Aime:
* Ian Turton:
* Jody Garnett: +1 initial motion
* Jukka Rahkonen:
* Kevin Smith:
* Simone Giannecchini:
* Torben Barsballe:
* Nuno Oliveira:
* Peter Smythe: 

## Links

* https://github.com/geoserver/docker/pull/102 