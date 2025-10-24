# GSIP 233 - Community Pending Release Profile

## Overview

We have 53 out of 63 community modules included in the same `communityRelease` profile including in the nightly builds.

This proposal defines a `pendingRelease` profile, allowing community module developer to share their work "as-is" on the website, and alongside source forge release downloads. This increased visibility is intended to share what is needed to complete the module (secure funds and development), and gather real world experience required to be promoted to an extension.

This proposal also acknowledges that the community module developer have given us permission to share their community modules directly from build server by a) including in `pending` profile (to compile) and b) including an `assembly.xml` for public to download and/or use in docker image.

The `ModuleStatus` data structure has a new flag, allowing the welcome page to show a note to administrators when community modules are installed, reminding administrators that these plugins need support to be completed.

### Proposed By

Jody

### Assigned to Release

Weekend ❤️ proposal, so no real schedule.

### State

* [x] Under Discussion
* [x] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

This proposal attempts to address some confusion / conflict around use of community modules with release downloads, with the understanding that people will do what they want. Updating the developer guide to acknowledging how `communityRelease` profile already works and is in use by community.

Any changes are opt-in by community module developers.

## Proposal

1. The [community module process](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html) in developer guide:

   * [Creating a community module](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html#creating-a-community-module) - unchanged
   * **Community Release Profile** - documentation updated
   * **Pending Release Profile** - new documentation
   * [Promoting a community module](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html#promoting-a-community-module) - unchanged

   The new heading outlines the "extension lite" requirements below. When ready to be published a community module developer
   submits a pull-request updating the `community/pom.xml` and user guide (including listing your their name as active developer)
   and a second pull-request updating the website `nightlyLatest.html` template for download link.

2. Welcome page warning for administrator indicating when community modules used. This notice can clearly indicate these modules require resources to be successful.
   
   > ⚠️ This GeoServer includes community modules shared "as-is" by developers seeking both:
   > the funding and volunteers to complete development;
   > along with the feedback and testing to be recognized as a stable extension.
   > See **module status** for details.
   >
   > * **GeoServer Access Control List authorization**, 2.28-SNAPSHOT, gabriel.roldan@camptocamp.com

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

       /** Email address(s) separated by comma, to show to GeoServer Admins in Module Status Page */
       String getContact();
   }
   ```

3. The communityPublish "extension lite" requirements:
   
   | requirement | community | pending | extension | notes |
   | -- | -- | -- | -- |  -- | 
   | general interest | required | required | required | not site-specific |
   | contact | developer | active developer | active maintainer | Active developer to review PRs |
   | stable |  |  | required | |
   | test coverage | | 30% | 60% |  |
   | QA checks |  | full-qa | full-qa |  |
   | IP Review | | required | required | headers + code providence |
   | User manual | | page | page | Function + limitations to address for graduation |
   | CLA | required | required | required | |
   | module status | | required | required | see below |
   | license notice | | required | required |  |
   | assembly | | required | required |  |

4. Build: Developer can opt-in depending on level of exposure desired:
   
   * `communityRelease` profile: Community module developer opt-in to include module in nightly build compilation.
     
     While this does not run tests, it does check if your community module compiles.
   
     GitHub workflow to run `communityRelease` tests on pull-request with `fail-at-end` so all community modules are compiled.
     The idea is to check if an API change (for example) specific community module needs to be fixed or excluded due to PR.
     Please tag author in the PR when excluding a community module, so they have a chance to restore their community module in the future.
     
     IDEA: Can GitHub workflow provide a nice message, or at least echo message, when community module fails to compile? See `add-pr-comment` GitHub action.

   * ``src/assembly/assembly.xml``: Community module developer opt-in to include module as nightly build download.
   
     Assembly packages module for distribution, including license information identified during providence review.
     
     This makes community module available on build server for public download and feedback. Be advised
     that community module may be mixed-in with public releases.
  
   * ``pendingRelease`` profile: Community module developer opt-in to include module on website for download.

5. Update `community/pom.xml` and introduce `pendingRelease` profile for publication distribution alongside each release.
   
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

6. Update the website release download pages with a clear "Pending" heading:
   
   *The following community modules are provided for you to try-out and are seeking additional funding to be completed.*
   *If you find these useful, please support their development directly or via sponsorship*.
   
   Listing community modules here is opt-in and community module developer can make the PR.

7. Update geoserver docker script with the new location above.

   This approach provides a stable URL to use when downloading extension modules
   and community modules during image startup. Allowing community modules to be used
   even when they are under active development.

### Backwards Compatibility

* This is a new feature for GeoServer, so no backwards compatibility issue for the Application
* Nightly builds will continue to publish to build server "community" folder preserving compatibility for geoserver docker, and kartoza docker images.
* geoserver docker, and kartoza docker images can be updated to take advantage of pending publish location

## Feedback

* https://discourse.osgeo.org/t/discussion-gsip-233-unsupported-extensions/147488

* Move from `release`,  `communityRelease` and `communityPublish` profiles (which are an internal build detail),
  to the more public friendly `extension`, `pending`, and `community` modules.

  The hope is that "pending" asks the question - what else is needed and how can I help?

* Set the QA checks for "pending" to be be "full-qa" rather than just formatting which was automatic

## Voting

Project Steering Committee:

* Alessio Fabiani: +1
* Andrea Aime: +1
* Ian Turton: +1
* Jody Garnett: +1 initial motion
* Jukka Rahkonen:
* Kevin Smith:
* Simone Giannecchini: +0
* Torben Barsballe: +1
* Nuno Oliveira:
* Peter Smythe: +1

## Links

* https://docs.geoserver.org/latest/en/developer/policies/community-modules.html
* https://github.com/geoserver/docker/pull/102 