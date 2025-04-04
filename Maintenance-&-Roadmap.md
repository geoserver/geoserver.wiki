This page is devoted to upcoming maintenance, version upgrades and cleanup activities (sometimes the results of incomplete [Proposals](Proposals)).

# 2025 Roadmap

The following have been highlighted from [2025 roadmap](https://geoserver.org/behind%20the%20scenes/2025/01/13/roadmap.html):

* [[GSIP-230]]:
  * [x] OGC API Core - support framework for implementing OGC API Services
  * [x] OGC API - Features
* CITE Certification
  * [x] [[Restore CITE Certification]]
* [GeoSever 3](https://geoserver.org/sponsor/gs3-crowdfunding)
  * [ ] [[Migrate to spring-framework-6]]
  * [ ] [[Migrate to spring-security 6]]
  * [ ] [[Remove spring-security-oauth plugin]]
  * [ ] [[Remove spring-security-keycloak plugin]]
  * [ ] [[Migrate to Jakarta Enterprise Edition]]
  * [ ] [[Upgrade to Apache Wicket 10]]
  * [ ] [[Upgrade to Java 17]]
  * [ ] [[Migrate to ImageN 1.0]]

Please visit each activities wiki page to coordinate the activity.

# 2024 Roadmap

The following projects have been taken from [2024 roadmap](https://geoserver.org/behind+the+scenes/2024/01/03/roadmap.html).

* [[Migrate documentation to mkdocs]] `<--` **Needs ordinary users to review!**
* [[Migrate to spring-framework-6]]
* [[Migrate to spring-security 6]]
* [[Remove spring-security-oauth plugin]]
* [[Remove spring-security-keycloak plugin]]
* [[Migrate to Jakarta Enterprise Edition]]
* [[Upgrade to Apache Wicket 10]]
* [[Upgrade to Java 17]]
* [[Migrate to ImageN 1.0]]

In addition to these projects, these users have volunteered to assist with testing.  Lead developers, please feel free to call upon them as needed:
* [[Testing volunteers]]

# Older tasks

Maintenance:

* [[Upgrade H2 1.x to 2.x]]
* [[Jakarta-EE]]

Quality assurance:

* [[Restore CITE Certification]]

Architecture and API:

* [[Consistent Event Notification]]

User experience:

* UI improvements - as discussed at [2016 code sprint](https://wiki.osgeo.org/wiki/GeoServer_Code_Sprint_2016)

If you have capacity to work on any of the following we welcome the assistance. The GeoServer PSC has access to a small amount of funding via OSGeo and [sponsorship](sponsor) to work on these activities.

# Completed

## GeoServer 2.21

* [[Update or replace Log4J 1 library]]
* [[Move build.geoserver.org to larger server]]

## GeoServer 2.20

* [[Move docs from S3 to OSGeo]]

## GeoServer 2.19

* [[CITE Test Upgrade]] - fork cite engine now that it is in github and work on certification

## GeoServer 2.18

* [[Migrate to OSGeo Infrastructure]]

## GeoServer 2.15

* Java 11 - will require replacement of service provider registry (as used in GeoTools)
  
  * See [[GSIP 171]] for activity

## GeoServer 2.12

* [[REST API Refresh]] - migrate to spring mvc, focus of [2017 code sprint](https://wiki.osgeo.org/wiki/Java_2017_Code_Sprint)

## GeoServer 2.9

* [[Spring 4 Upgrade]] - required for Java 8 compatibility
* Upgrade to Java 8 - thanks Justin
* [[Wicket migration code sprint]] - see [2016 code sprint](https://wiki.osgeo.org/wiki/GeoServer_Code_Sprint_2016) for details and sponsors
* [Cleaning up File References](Cleaning-up-File-References) - follow up to resource store api work