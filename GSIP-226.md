# GSIP 226 - GeoServer 3

## Overview

The number of changes associated with the spring-framework-6 update are significant enough to warrant a new major release.

### Proposed By

Jody Garnett

### Assigned to Release

This proposal is for GeoServer 3.0.0-M0

### State

* [x] Under Discussion
* [x] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

The number of changes associated with the [roadmap](https://geoserver.org/behind%20the%20scenes/2024/01/03/roadmap.html) spring-framework-6 update are significant enough to warrant a new major release:

* Migrate to spring-framework-6, which requires changing to Jakarta Enterprise Edition (Tomcat 10 and Jetty 12)
* Migrate to spring-security 6 necessitating the replacement of spring-security-oauth and spring-security-keycloak plugins
* Changing to Java 17 minimum
* Replacing our Java Advanced Imaging raster processing engine with for ImageN (mixing in JAI-Ext operators for a complete solution)
* Updating tp Wicket 10, which will require implementing our own dialogs.

We have held off making a new major release for two reasons addressed below:

* Making a new major release results in a non trivial expense for those who need to do a formal configuration management procedure before updating a major version.

  It has been fifteen years since [GeoServer 2.0 was released](https://geoserver.org/announcements/features/2009/10/27/geoserver-2-0-released.html). You should probably do a formal review more often than that. With the amount of change proposed an any feedback from your formal review process would be of benefit to the GeoServer project team.

* Aspirational goal to only update the version number when we changed the data directory compatibility.
  
  While change of data directory marked the boundary between GeoServer 1 and GeoServer 2.
  The user experience change from STRUTS to Wicket was more significantly noticed by Users.
  
## Proposal

Assuming [crowdfunding](https://geoserver.org/behind%20the%20scenes/2024/09/10/gs3.html) appeal is successful the proposal is:

* Change from `<major>.<minor>.<incremental>`: 2.22-M0, 2.22-RC, 2.22.0 2.22.1
  
  Treating `SNAPSHOT` like an incremental dot release: `2.22-SNAPSHOT`
  
  Tagging off the branch:
  
  ```
  2.22.x: 2.22-SNAPSHOT -- 2.22-SNAPSHOT -- 2.22-SNAPSHOT
               \              \                \
               2.22-RC        2.22.0          2.22.1
               (tag)          (tag)           (tag)
  ``` 
  
  While the tag is not included in the 2.22.x commit history, the tag is available to start a new patch branch
  for emergency 2.22.0 fix. There is a small conflict with `2.22-SNAPSHOT` being used on two active branches.
  ``` 
                              (tag) 
                              2.22.0
                                 \
  2.22.0.x:                     2.22-SNAPSHOT -- fixes -- 2.22-SNAPSHOT
                                                            \
                                                           2.22.0-1
                                                           (tag)
  ```
  
  Note: The patch release takes the place of the existing 2.22.0 release on the download page.
  
* Change to `<major>.<minor>.<incremental>-<qualifier>`: 3.0-M0, 3.0-RC, 3.0.0 3.0.1

  Handling `SNAPSHOT` as a qualifier: `3.0.0-SNAPSHOT`
  
  Tagging a release on the branch:
  
  ```
  3.0.x: 3.0.0-SNAPSHOT -- 3.0.0-RC -- 3.0.0-SNAPSHOT -- 3.0.0 -- 3.0.1-SNAPSHOT -- 3.0.1 -- 3.0.2-SNAPSHOT
                           (tag)                         (tag)                      (tag)
  ```
  
  If a patch branch is required `3.0.0` tag branches to continue with the `3.0.0-SNAPSHOT`:
  ```
                           (tag)
  3.0.x: 3.0.0-SNAPSHOT -- 3.0.0 -- 3.0.1-SNAPSHOT
                             \
  3.0.0.x:                  3.0.0-SNAPSHOT -- 3.0.0-1 -- 3.0.0-SNAPSHOT
                                               (tag)
  ```
  
  Note: The patch release `3.0.0-1` takes the place of the existing 3.0.0 release on the download page.

This approach is compatible with maven release plugin:

```
mvn --batch-mode -Prelease,communityRelease release:update-versions -DdevelopmentVersion=3.0.0-RC
```

Reference:

* https://maven.apache.org/guides/mini/guide-naming-conventions.html

### Backwards Compatibility

Data directory and configuration:

* data directory structure remains unchanged
* data object definition remains unchanged, for jdbc-config

REST API changes:

* http://localhost:8080/geoserver/rest/ - forwards to v1 below
* http://localhost:8080/geoserver/rest/v1

## Feedback

Q: I have not seen this before? Any projects that use it...

* https://github.com/geonetwork/core-geonetwork/blob/main/pom.xml

Q: Huh? really 

Yes here are the examples from the [maven docs](https://maven.apache.org/guides/mini/guide-naming-conventions.html):

```
// Examples
1.0.0
2.3.2
3.5.42

// Pre-releases
1.0.0-beta
1.0.0-M1
1.0.0-rc2

// Snapshots
1.0.1-SNAPSHOT
```




## Voting

Project Steering Committee:

* Alessio Fabiani:
* Andrea Aime:
* Ian Turton:
* Jody Garnett: +1 initial motion
* Jukka Rahkonen: +1
* Kevin Smith:
* Simone Giannecchini:
* Torben Barsballe:
* Nuno Oliveira:
* Peter Smythe: +1

## Links

* https://osgeo-org.atlassian.net/browse/GEOS-12257
* [[GeoServer 3]] (development)
  * [Project Plan](https://docs.google.com/document/d/1EmI1kDsqeoxB9GANiiaZy56RY0pWbl6GqD4fq8EJ4oo/edit?tab=t.0#heading=h.u9va0zovek8y)
* [GeoServer 3 Crowdfunding](https://geoserver.org/sponsor/gs3-crowdfunding) (Includes FAQ)
  * [GeoServer 3 Call for Crowdfunding](https://geoserver.org/behind%20the%20scenes/2024/09/10/gs3.html) (blog)
* [GeoServer 2024 Roadmap Planning](https://geoserver.org/behind%20the%20scenes/2024/01/03/roadmap.html) (blog)
  * [GeoServer 2024 Q3 Developer Update](https://geoserver.org/behind%20the%20scenes/2024/07/22/developer-update.html) (blog)
  * [GeoServer 2024 Q4 Developer Update](https://geoserver.org/behind%20the%20scenes/2024/10/04/developer-update.html) (blog)
* [GeoServer 2025 Roadmap](https://geoserver.org/behind%20the%20scenes/2025/01/13/roadmap.html) (blog)
  * [GeoServer 2025 Q2 Developer Update](https://geoserver.org/behind%20the%20scenes/2025/05/13/developer-update.html) (blog)