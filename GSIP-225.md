# GSIP 225 - Migrate geoserver-users from SourceForge to Discourse

## Overview

Migrate geoserver-users email list to [discourse.osgeo.org](https://discourse.osgeo.org/) group.

### Proposed By

Jody Garnett

### Assigned to Release

This proposal is for GeoServer 2.26.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

Offer forum for geoserver-users discussion and questions, while maintaining email experience for those who desire.

* Ease of use: sign-in using credentials you already have on hand
* Deduplication: Forum workflow allows questions to stay answered, rather than repeated
* Alternative to email list

## Proposal

1. Setup a geoserver-users@discourse.osgeo.org group, email workflow will be maintained via new email address.
2. Initial content obtain via export of SourceForge mbox to preserve project history
3. Update website [GeoServer Community](https://geoserver.org/comm/) instructions.
4. During transition the SourceForge email list footer will provide instructions on how to change.
   
   > This mailing list has moved to https://discourse.osgeo.org/c/geoserver-users
   > You may 

5. The SourceForge email list will be archived after 1-2 months, corresponding with release of GeoServer 2.26.0 for maximum visibility.
   
   At this time a second import of the SourceForge mbox will occur collecting the diff of any email sent during the transition period.

### Backwards Compatibility

Existing subscribers of geoserver-users@sourceforge.net will need to subscribe to geoserver-users@discourse.osgeo.org in order to retain email experience.

## Feedback

* This proposal improves geoserver-users accessibility, but does change the story for *engagement* by existing developers, or *attracting* additional developer resources
* [How do I use Discourse via email](https://discourse.mozilla.org/t/how-do-i-use-discourse-via-email/15279)
* Does it really matter about a forum? Well [gis.stackexchange.com #geoserver](https://gis.stackexchange.com/questions/tagged/geoserver) has similar level of activity to geoserver-users email list.

## Voting

Project Steering Committee:

* Alessio Fabiani:
* Andrea Aime:
* Ian Turton:
* Jody Garnett: +1 Initial Motion
* Jukka Rahkonen:
* Kevin Smith:
* Simone Giannecchini:
* Torben Barsballe:
* Nuno Oliveira:
* Peter Smythe: 

## Links

* https://discourse.staging.osgeo.org/c/geoserver-users if you wish to try the forum experience 
* [GeoTools / GeoServer Meeting 2019-03-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2019-03-02-tt5142734.html)