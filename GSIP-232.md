# GSIP 232 - Upgrade GeoServer and GeoWebCache Build to Java 17

## Overview

This proposal upgrades GeoServer and GeoWebCache to use Java 17 as the minimum baseline Java version, implementing the Java 17 requirement established in [GSIP-226](https://github.com/geoserver/geoserver/wiki/GSIP-2260) for GeoServer 3.0. This upgrade is essential for enabling the migration to Spring Framework 6 and coordinates with the companion GeoTools Java 17 migration to ensure compatibility across the entire GeoServer ecosystem.

### Proposed By

Gabriel Roldan

### Assigned to Release

* GeoServer 2.28.0
* GeoWebCache 1.28.0

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

GSIP-226 defines GeoServer 3.0 as a major version upgrade driven by significant technological changes including Spring Framework 6, Jakarta EE, and Spring Security 6. The Java 17 baseline is fundamental to enabling these modernizations.

This proposal works in tandem with the [GeoTools Java 17 migration proposal](https://github.com/geotools/geotools/wiki/Migrate-GeoTools-to-Java-17), ensuring coordinated upgrades across the entire GeoServer ecosystem stack.

While GeoServer and GeoWebCache can currently run on Java 17, the build infrastructure needs updates to enforce Java 17 as the minimum version and address module system restrictions during compilation.

## Proposal

Upgrade GeoServer and GeoWebCache build infrastructure to use Java 17 as the minimum baseline, implemented in two phases within GeoServer 3.0 Milestone 1:

**Phase 1: Build Infrastructure Stabilization**
- Update Maven build configuration to enforce Java 17 minimum requirement for both GeoServer and GeoWebCache
- Upgrade GitHub Actions workflows to use Java 17, remove Java 11 CI jobs
- Update plugin versions for Java 17 compatibility across both projects
  - Address newly reported Error Prone issues 
- Centralize plugin version management in root pom's pluginManagement sections
- Configure JVM module system settings for build compatibility
- Update Jenkins build configurations for main branches
- Documentation Updates:
  - Update developer documentation with Java 17 requirements
  - Note breaking change in upgrade documentation
  - Update build instructions for both projects

**Phase 2: Code Modernization (after Phase 1 stable)**
- Apply OpenRewrite "Migrate to Java 17" recipe to modernize codebase
- Adopt Java 17 language features (text blocks, pattern matching, sealed classes, etc.)
- Exclude JakartaEE migration (reserved for subsequent milestones per GSIP-226)

### Backwards Compatibility

**Breaking Changes:**
- Minimum Java version increases from 11 to 17 (as defined in GSIP-226)
- Build environment requires additional JVM module system configuration

**Runtime Compatibility:**
- Existing GeoServer/GeoWebCache installations running on Java 17+ will continue to work
- No changes to REST APIs, configuration, or data formats
- No changes to plugin interfaces or extension points
- Data directory structure remains unchanged (per GSIP-226)

**Forward Compatibility:**
- Prepares codebase for Spring Framework 6 migration
- Enables subsequent GSIP-226 technological upgrades
- Maintains REST API v1 forward compatibility approach

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani:
* Andrea Aime:
* Ian Turton:
* Jody Garnett: +1
* Jukka Rahkonen:
* Kevin Smith: +1
* Simone Giannecchini:
* Torben Barsballe:
* Nuno Oliveira:
* Peter Smythe: +1

Community support:

* Gabriel: +1 (initial proposal)

## Links

* [GSIP-226: GeoServer 3.0](https://github.com/geoserver/geoserver/wiki/GSIP-226)
* [GeoTools Java 17 Migration Proposal](https://github.com/geotools/geotools/wiki/Migrate-GeoTools-to-Java-17)
* [Spring Framework 6 Java 17 requirement](https://spring.io/blog/2021/09/02/a-java-17-and-jakarta-ee-9-baseline-for-spring-framework-6)
* [OpenRewrite Java 17 Migration](https://docs.openrewrite.org/recipes/java/migrate/upgradetojava17)
*  Branch:
   * [GeoServer](https://github.com/groldan/geoserver/tree/geoserver3/java17)
   * [GeoWebCache](https://github.com/groldan/geowebcache/tree/geoserver3/java17)
