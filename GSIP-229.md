# GSIP 229 - File system access isolation 

## Overview

In this proposal new settings are discussed, that will allow a GeoServer administrator
to limit file system access for workspace administrators, sandboxing each in a separate
data sub-tree of competence.

In addition, the setting will also be available as a system or environment variable 
that a system administrator can configure. This will also limit file system access to the GeoServer administrator.

### Proposed By

Andrea Aime

### Assigned to Release

This proposal is meant for GeoServer 2.27, 2.26 and 2.25 (see also backwards compatibility notes).

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

When setting up a new store, a workspace administrator can browse the entire file system contents, in terms of directory
and file names, within the limits of what the user running GeoServer can see. The same goes for the full GeoServer administrator.
This is at the same time distracting and potentially dangerous: the full file system can contain many restricted information,
and most of those won't be useful as a data source.

## Proposal

### Configuration

Allow to set up a directory in the file system, that is meant to be the root of all data managed by GeoServer. 
This matches a common practice, for example, under Linux systems, file-based data (raster or vector) is often located 
under a directory called ``/var/lib/geoserver`` (or a similar name under the ``/var`` tree).

A new "data sandbox" will be configured in the GeoServer interface. 
Every workspace admin will be isolated inside such data root following this pattern:

``<data_root>/<workspace_name>``

For example, if ``/var/lib/geoserver`` is configured as the data root from the UI,
and a workspace administrator with access to workspaces ``ws1`` and ``ws2``
tries to configure a new store, GeoServer will only allow access to ``/var/lib/geoserver/ws1``
and ``/var/lib/geoserver/ws2``. 
In this same setup if the full administrator tries to configure a data store, the whole file 
system will be accessible.

```
/var
|--/lib
   |--/geoserver
      |--/ws1
      |--/ws2
      ...
```
However, if a system administrator sets up a ``GEOSERVER_DATA_SANDBOX`` through an environment
variable, at that same location, then also the GeoServer full administrator will be limited 
to the contents of ``/var/lib/geoserver``.



### Backwards Compatibility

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
* Peter Smythe: 

## Links

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/GSIP-1234-discussion-tt5135281.html)
* [Pull Request 123](https://github.com/geoserver/geoserver/pull/123)
* [GeoTools / GeoServer Meeting 2019-03-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2019-03-02-tt5142734.html)