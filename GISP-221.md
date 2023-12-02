# GSIP 221 - MkDocs

## Overview

Change from sphinx-build and reStructuredText to mkdocs and MarkDown.

Documentation is migrated for all active branches using a pandoc and a translation script.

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


The destination:

* mkdocs build is faster, and responsive when editing

* the search actually works

* the material theme is very good and well supported

* mkdocs.yml requires a navigation tree of all pages

* Pros: Some of the advanced features we enjoy like literal-include are covered by markdown extensions 

* Cons: We give up some explicit features (guilabel, menuselection, file, download) and can make do with a clear writing guideline. It seems I may of been the only person appreciating these capabilities of sphinx-build

* version management for docs is much nicer

The Journey is tough but the destination appears worth it.

* Convert content only during migration, no rewrites at the same time (painful lesson from confluence to sphinx-build migration)

* Convert only using a script in order to update all active branches (see http://github.com/jodygarnett/translate)

  * The script uses ``pandoc`` and then cleans up the mess for any ``sphinx-build`` directives that pandoc cannot support
  * A lot of the work went into reverse engineering `doc` and `ref` directives, and processing `toctree` directives that we would not wish to do by hand. These are all sphinx-build directives that require knowledge of documentation structure beyond a single file.
  * With such a powerful script it was often faster to fix problems in RST and re-convert (example for unexpected block quotes due to indenting)

* Compare geonetwork: [sphinx-build](https://geonetwork-opensource.org/manuals/4.0.x/en/overview/index.html) vs [mkdocs](https://docs.geonetwork-opensource.org/4.2/)

  Using automation it was even possible to migrate old versions that nobody wished to touch, making use of version selector possible even for very old content: geonetwork: [4.2](https://docs.geonetwork-opensource.org/4.2/), [3.12](https://docs.geonetwork-opensource.org/3.12/), [2.10](https://docs.geonetwork-opensource.org/2.10/)

### Backwards Compatibility

This is a breaking change to the documentation build system.

To mitigate the effects of this change the proposal is to update all active branches at the same time.

## Feedback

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

## Links

* https://github.com/geotools/geotools/wiki/MkDocs 
