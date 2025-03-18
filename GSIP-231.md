# GSIP 231- Promote data_dir catalog loader to core 

## Overview

Enhance GeoServer's core catalog loading by integrating the `datadir-catalog-loader` community module, delivering faster startup times, improved scalability for large data directories, and reliable operation across diverse storage systems. Key improvements include a single directory traversal, parallel parsing with a work-stealing thread pool, sequential addition of unsafe catalog objects to prevent deadlocks, and optimized I/O for network filesystems like NFS.

### Proposed By

Gabriel Roldan

### Assigned to Release

2.27.0

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

The `datadir-catalog-loader` community module offers significant improvements to GeoServer’s startup performance, particularly for large catalogs and deployments on network filesystems (e.g., NFS, Samba). Building on the solid foundation of the existing DefaultGeoServerLoader, it introduces optimizations that make it an attractive drop-in replacement for a wide range of use cases. Key benefits include:

* **Improved Startup Times**:
  * Local SSD/NVMe: Up to 3x faster catalog loading (e.g., 85.2s to 28.0s for 100K layers, 792s to 276s for 1M layers).
  * Network Filesystems: Order-of-magnitude improvements (depending on network bandwidth), due to optimized I/O and single directory traversal.
  * Real-world Example: A catalog with ~80,000 layers and hundreds of workspaces reduced startup from 40 minutes to 4 minutes.
* **Scalability**: Efficiently handles catalogs with thousands to millions of configuration objects, leveraging parallel parsing and work-stealing thread pools.
* **Reliability**: Prevents Spring-related deadlocks (e.g., from `GeoServerExtensions.bean()`) by parsing in parallel and adding unsafe objects (stores, resources, layers) sequentially in the main thread.
* **Proven in Production**: Since 2022, GeoServer Cloud has used datadir-catalog-loader as the default data directory loader in several production deployments. These include environments with thousands of workspaces and hundreds of thousands of layers, backing applications that implement multitenancy, demonstrating its stability and scalability in real-world, enterprise-grade scenarios.

This proposal aligns with GeoServer's goal of enhancing performance and reliability for enterprise-scale deployments while complementing the capabilities of the current loader.

## Proposal

Promote the `datadir-catalog-loader` from a community module to GeoServer's core (`gs-main`) as the default catalog loader, offering an optimized alternative to the existing `DefaultGeoServerLoader` for most scenarios. Specific actions include:

Actions needed for graduation:

* Moving the module code from community to core
* Moving community documentation to configuration section
* Adding a note to update instructions
* Document environmental variables `GEOSERVER_DATA_DIR_LOADER_ENABLED` and `GEOSERVER_DATA_DIR_LOADER_THREADS` on application properties configuration page.

### Extension status requirements

The developers guide lists [several requirements](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html#id2) for community modules graduating to an extension:

1. The module has at least a “handful” of users

   * [x] Startup performance is important to everyone

2. The module has a designated and active maintainer

   * [ ] n/a - functionality is moving to core

3. The module is considered “stable” by the majority of the PSC

   * [ ] Module scope is stable, however QA and public feedback would be appreciated.

4. The module maintains 40% test coverage

   * [x] 85% according to `mvn clean install -Pjacoco` on `gs-main`

5. The module has no IP violations

   * [x] The code was developed by Gabriel Roldan under Camptocamp support contracts

6. The module has a page in the user manual

   * [x] [DataDirectory Catalog Loader](https://docs.geoserver.org/main/en/user/community/datadir-catalog-loader/index.html) 

7. The maintainer has signed the GeoServer Contributor Agreement

   * [x] OSGeo CLA signed

Finally, while not on the checklist, the module passes the QA checks.

## Voting

Project Steering Committee:

* Alessio Fabiani: 
* Andrea Aime: +1
* Ian Turton: 
* Jody Garnett: +1
* Jukka Rahkonen: 
* Kevin Smith: 
* Simone Giannecchini: +0
* Torben Barsballe:  
* Nuno Oliveira: 
* Peter Smythe: +1

## Links

- https://osgeo-org.atlassian.net/browse/GEOS-11284
- https://github.com/geoserver/geoserver/pull/8370
- https://discourse.osgeo.org/t/geos-11284-promote-community-module-datadir-catalog-loader-to-core/113312
