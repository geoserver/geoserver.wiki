# GSIP 232- Promote data_dir catalog loader to core 

## Overview

Performance improvements with: single directory traversal to read catalog and configuration; deferred password decryption (avoiding deadlocks); and parallel loading of files and xml parsing.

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

This community module offers improved startup time and is a drop-in replacement.

* Improved Startup Times:

  * For catalogs stored on a local disk performance improvement can exceed 30%, reducing initialization times.
  * On network filesystems (e.g., NFS), the improvement can reach one order of magnitude, as the module optimizes I/O operations that are inefficient on such storage systems.
  * In a real-world case involving a catalog with approximately 80,000 layers, hundreds of workspaces, and workspace-specific service configurations, the startup time was reduced from 40 minutes to just 4 minutes using this module.

* Optimized for NFS: Single directory traversal minimizes the number of file operations, addressing inefficiencies in network filesystems.

* Scalable Solution for Large Catalogs: Handles catalogs with thousands of configurations without compromising performance.
## Proposal

Actions needed for graduation:

* Moving the module code from community to core
* Moving community documentation to configuration section
* Adding a note to update instructions
* Document environmental variables ``DATADIR_LOADER_ENABLED`` and ``DATADIR_LOAD_PARALLELISM`` on application properties configuration page.

### Extension status requirements

The developers guide lists [several requirements](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html#id2) for community modules graduating to an extension:

1. The module has at least a “handful” of users

   * [x] Startup performance is important to everyone

2. The module has a designated and active maintainer

   * [ ] n/a - functionality is moving to core

3. The module is considered “stable” by the majority of the PSC

   * [ ] Module scope is stable, however QA and public feedback would be appreciated.

4. The module maintains 40% test coverage

   * [ ] Not sure

5. The module has no IP violations

   * [ ] The code was developed by Gabe from core

6. The module has a page in the user manual

   * [x] [DataDirectory Catalog Loader](https://docs.geoserver.org/main/en/user/community/datadir-catalog-loader/index.html) 

7. The maintainer has signed the GeoServer Contributor Agreement

   * [x] OSGeo CLA signed

Finally, while not on the checklist, the module passes the QA checks.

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
* Peter Smythe: 

## Links

- https://osgeo-org.atlassian.net/browse/GEOS-11284
- https://github.com/geoserver/geoserver/pull/8370