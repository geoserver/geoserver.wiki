# GSIP 233 - Community Download Profile

## Overview

We have 53 out of 63 community modules included in the same `communityRelease` profile including in the nightly builds.

This proposal defines a `communityDownload` profile, allowing community module developer to share their work "as-is" on the website, and alongside source forge release download. This increased visibility is intended to share what is needed to complete the module (secure funds and development), and gather real world experience required to be promoted to an extension.

This proposal also acknowledges that the community module developer have given us permission to share some community modules directly from build server by a) including in `communityRelease` profile (to compile) and b) including an assembly for public to download and/or use in docker image.

The `ModuleStatus` data structure has a new flag, allowing the welcome page will produce a warning if community modules are installed, reminding administrators that these plugins need support to be completed.

### Proposed By

Jody

### Assigned to Release

Weekend community ❤️ proposal, so no real schedule.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

Define an "extension lite" minimal requirements allowing pre-release distribution of a community module. This is specifically to provide downloads for docker images like kartoza which mix of release and community artifacts together.

This is resolved with some technical changes (welcome page feeback for GeoServer admin) and social changes, acknowledging how `communityRelease` profile already works and is in use by community. 

## Proposal

1. The [community module process](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html) in developer guide:

   * [Creating a community module](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html#creating-a-community-module) - unchanged
   * **Community Release Profile** - documentation updated
   * **Community Download Profile** - new documentation
   * [Promoting a community module](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html#promoting-a-community-module) - unchanged

   The new heading outlines the "extension lite" requirements below. When ready to be released a community module developer
   submits a pull-request updating the `community/pom.xml` and user guide (including listing your their name as active developer)
   and a second pull-request updating the website `nightlyLatest.html` template.
  
2. The communityDownload "extension lite" requirements:
   
   | requirement | communityRelease | communityDownload | extension | notes |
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

3. Build: Developer can opt-in depending on level of exposure desired:
   
   * `communityRelease` profile: includes module in nightly build compilation.
     
     While this does not run tests, it does check if your community module compiles.
   
   * Community module maintain independent ``src/assembly/assembly.xml``
   
     Assembly packages module for distribution, including license information identified during providence review.
     
     This makes community module available on build server for public download and feedback. Be advised
     that community module may be mixed-in with public releases.

   * GitHub workflow to run `communityRelease` tests on pull-request with `fail-at-end` so all community modules are tested.
     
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

5. Review `community/pom.xml` and introduce `communityReleasePublish` profile to shorter list for distribution alongside each release.
   
   This is opt-in, so community module developer will need to make a PR to be included.
   
   Modify release script to upload these to SF in an "community" folder:
   
   ```
   GeoServer/2.28.0/extensions/geoserver-2.28.0-app-schema-plugin.zip
   GeoServer/2.28.0/extensions/...
   GeoServer/2.28.0/community/geoserver-2.28.0-acl-plugin.zip
   GeoServer/2.28.0/community/...
   GeoServer/2.28.0/geoserver-28.28.0-bin.zip
   GeoServer/2.28.0/geoserver-28.28.0-war.zip
   GeoServer/2.28.0/...
   ```

7. Update the website release download pages with a clear "Community" heading:
   
   *The following community modules are provided for you to try-out and are seeking additional funding to be completed.*
   *If you find these useful, please support their development directly or via sponsorship*.
   
   Listing community modules here is opt-in and community module developer can make the PR.

8. Update geoserver docker script with the new location above.

   This approach provides a stable URL to use when downloading extension modules
   and community modules during image startup. Allowing community modules to be used
   even when they are under active development.

### Backwards Compatibility

* This is a new feature for GeoServer, so no backwards compatibility issue for the Application
* Nightly builds will continue to publish to build server "community" folder preserving compatibility for geoserver docker, and kartoza docker images.
* geoserver docker, and kartoza docker images can be updated to take advantage of community publish location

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