# GSIP 221 - MkDocs

## Overview

Change from sphinx-build and reStructuredText to mkdocs and MarkDown.

* mkdocs build is faster, and responsive when editing with a live preview

* the search actually works, and there is a version switcher

* [material-for-mkdocs](https://squidfunk.github.io/mkdocs-material/) theme is very good and well supported

* Pros: Some of the advanced features we enjoy like literal-include are covered by markdown extensions 

* Cons: We give up some explicit features (guilabel, menuselection, file, download) so we will need clear writing guidelines for consistency

* Compare geoserver: [sphinx-build](https://docs.geoserver.org/latest/en/user/) vs [mkdocs](https://jodygarnett.github.io/geoserver/) preview 
* Compare geonetwork: [sphinx-build](https://geonetwork-opensource.org/manuals/4.0.x/en/overview/index.html) vs [mkdocs](https://docs.geonetwork-opensource.org/4.2/) which uses version selector for older content.

<img width="1159" alt="image" src="https://github.com/geoserver/geoserver/assets/629681/f5706e5d-f7c0-4b18-98a3-e53e4bedb307">

### Proposed By

Jody Garnett (geocat.net)

Krishna Lodha (rottengrapes.tech)

### Assigned to Release

This proposal is for all active branches (GeoServer 2.25, 2.24.x, 2.23.x).

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

The complexity of sphinx-build is cited as a difficulty of working with GeoServer documentation. Truthfully we have used many advanced features of sphinx-build over the years making our documentation complicated.

By changing to Markdown this proposal aims to lower the barrier of participation. 

## Proposal

Change from sphinx-build and reStructuredText to mkdocs and MarkDown. 

* Convert content only during migration, no rewrites at the same time (painful lesson from confluence to sphinx-build migration)

* Convert only using a script, no editing by hand. in order to update all active branches:
  
  * See http://github.com/jodygarnett/translate
  * The script uses ``pandoc`` and then cleans up the mess for any ``sphinx-build`` directives that pandoc cannot support
  * Indexes rst content into `anchors.txt` file, in oder to process `doc`, `ref` and `toctree` directives
    In general script needs to handle sphinx-build directives that require knowledge of documentation structure beyond a single file.
  * With this approach it is faster to fix common problems in RST and re-convert (example for unexpected block quotes due to indenting)

* The structure is similar, with an ``mkdocs.yml`` providing settings and a navigation tree of pages
  
  ```
  /docs/en/user/docs/index.md
  /docs/en/user/mkdocs.yml
  /docs/en/build.xml
  /docs/en/requirements.txt
  ```

  mkdocs is a python build system, so the existing nightly builds and workflow will remain the same

### Backwards Compatibility

This is a breaking change to the documentation build system.

To mitigate the effects of this change the proposal is to update all active branches at the same time.

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani:
* Andrea Aime:
* Ian Turton:
* Jody Garnett: +1 (initial motion)
* Jukka Rahkonen:
* Kevin Smith:
* Simone Giannecchini:
* Torben Barsballe:
* Nuno Oliveira:

Community support:

* Krishna Lodha (initial motion)

## Links

* https://osgeo-org.atlassian.net/browse/GEOS-11221
* https://github.com/geoserver/geoserver/tree/mkdocs
* https://github.com/geotools/geotools/wiki/MkDocs 
