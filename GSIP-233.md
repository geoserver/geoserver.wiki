# GSIP 233 - Community Release Requirements 

## Overview

We have 53 out of 63 community modules included in the same "communityRelease" profile including in the nightly builds.

This proposal tightens up the requirements so we can include a portion of these "as-is" in the release downloads, both to secure funds and gather real world experience required to be promoted to an extension.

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

Define an "extension lite" minimal requirements allowing distribution of a community module. This is specifically to provide downloads for docker images like kartoza which mix of release and community artifacts together.

## Proposal

1. The [community module process](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html) in developer guide:

   * [Creating a community module](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html#creating-a-community-module) - unchanged
   * **Releasing a community module** - new addition covered by this proposal 
   * [Promoting a community module](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html#promoting-a-community-module) - unchanged

   The new heading outlines the "extension lite" requirements below. When ready to be released a community module developer
   submits a pull-request updating the `community/pom.xml` and user guide (including listing your their name as active developer).
  
2. The communityRelease "extension lite" requirements:
   
   | requirement | community | communityRelease | extension | notes |
   | -- | -- | -- | -- |  -- | 
   | general interest | required | required | required | not site-specific |
   | contact | developer | active developer | active maintainer | Active developer to review PRs |
   | stable |  |  | required | |
   | test coverage | | 30% | 60% |  |
   | QA checks |  | formatting | full-qa |  |
   | IP Review | | required | required | headers + code providence |
   | User manual | | page | page | Function + limitations to address for graduation |
   | CLA | required | required | required | |
   | module status | | required | required | see below |
   | license notice | | required | required |  |
   | assembly | | required | required |  |

3. Build:
   
   * Community module maintain independent ``src/assembly/assembly.xml``
   
     Assembly packages module for distribution, including license information identified during providence review.

   * GitHub workflow to run communityRelease tests on pull-request with `fail-at-end` so all community modules are tested.
     
     Goal check if an API change (for example) specific community module needs to be fixed or excluded.
     Please tag author in the PR when excluding a community module, so they have a chance to restore their community module in the future.
     
     research: Can workflow provide a nice message, or at least echo a statement? Use add-pr-comment get hub action. 

4. Welcome page warning for administrator indicating when community modules used.
   
   *This notice can clearly indicate these modules require resources to be successful.*

   ModuleStatus API change:
   
   ```java
   public interface ModuleStatus {
       Enum Category {
         CORE;
         EXTENSION;
         COMMUNITY
       }

       /** Matches the community module documentation */
       Category getCategory();

       /** Email address(s) separated by comma, to show to GeoServer Admins */
       String getModuleContacts();
   }
   ```

5. Review `community/pom.xml` and update `communityRelease` profile to shorter list for distribution.

   Contact each "communityRelease" module author to ask if they wish to share their support "as-is" for release.
   
6. Modify release script to upload these to SF in an "community" folder:
   
   ```
   GeoServer/2.28.0/extensions/geoserver-2.28.0-app-schema-plugin.zip
   GeoServer/2.28.0/extensions/...
   GeoServer/2.28.0/community/geoserver-2.28.0-acl-plugin.zip
   GeoServer/2.28.0/community/...
   GeoServer/2.28.0/geoserver-28.28.0-bin.zip
   GeoServer/2.28.0/geoserver-28.28.0-war.zip
   GeoServer/2.28.0/...
   ```

7. Update the release template with a clear "Community" heading:
   
   *The following community modules are provided for you to try-out and are seeking additional funding to be completed.*
   *If you find these useful, please support their development directly or via sponsorship*.

8. Update geoserver docker script with the new location above.

   This approach provides a stable URL to use when downloading extension modules
   and community modules during image startup. Allowing community modules to be used
   even when they are under active development.

### Backwards Compatibility

* This is a new feature for GeoServer, so no backwards compatibility issue for the Application
* Nightly builds will continue to publish to "community" folder preserving compatibility for geoserver docker, and kartoza docker images.
* geoserver docker, and kartoza docker images can be updated to take advantage of new release location

## Feedback

* https://discourse.osgeo.org/t/discussion-gsip-233-unsupported-extensions/147488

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

* https://docs.geoserver.org/latest/en/developer/policies/community-modules.html
* https://github.com/geoserver/docker/pull/102 

## POTENTIAL CANDIDATES

* The following candidates are considered, with a note if the GS3 project has plans to migrate to GeoServer 3.
   
   | community module | release | notes |
   | ---------------- | ------- | ----- |
   | acl | yes | geoserver-cloud |
   | backup-restore |  |  |
   | cog | yes | | gs3 |
   | colormap |  |  |
   | cov-json |  |  |
   | dds |  |  |
   | dyndimension | no | wicket 9 regression |
   | elasticsearch | yes | gs3 |
   | features-autopopulate |  |  |
   | features-templating | yes | gs3 |
   | flatgeobuf |  |  |
   | gdal |  |  |
   | geoparquet | yes | gs3 |
   | geopkg |  |  |
   | gpxppio |  |  |
   | graticule | yes | gs3 |
   | gsr |  |  |
   | gwc-azure-blob | yes | gs3 |
   | gwc-mbtiles |  |  |
   | gwc-sqlite |  |  |
   | hz-cluster | yes | gs3 |
   | importer-jdbc |  |  |
   | jdbcconfig | yes | gs3 |
   | jdbcstore | yes | gs3 |
   | jms-cluster | yes | gs3 |
   | jwt-headers | yes | gs3 |
   | libdeflate | yes | gs3 |
   | mbtiles |  |  |
   | mbtiles-store |  |  |
   | monitor-kafka |  |  |
   | monitor-micrometer |  |  |
   | ncwms | yes | gs3 |
   | netcdf-ghrsst |  |  |
   | notification |  |  |
   | notification-common |  |  |
   | notification-geonode |  |  |
   | ogcapi | yes | gs3 |
   | oseo | yes | gs3 |
   | proxy-base-ext | yes | gs3 |
   | rest-openapi | yes | gs3 |
   | s3-geotiff |  |  |
   | schemaless-features | yes | gs3 |
   | security |  |  |
   | smart-data-loader | yes | gs3 |
   | solr |  |  |
   | spatialjson |  |  |
   | stac-datastore | yes | gs3 |
   | taskmanager |  |  |
   | vector-mosaic | yes | gs3 |
   | vsi |  |  |
   | web-ogr |  |  |
   | web-service-aut |  |  |h
   | webp |  |  |
   | wfs-freemarker | yes | gs3 |
   | wps-download-netcdf  |  |  |
   | wps-longitudinal-profile | yes | used by GeoOrchestra |
   | wps-remote |  |  |
   