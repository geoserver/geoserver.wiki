# GSIP 238 - UI / UX Refresh

## Overview

As part of GeoServer 3 activity we have the opportunity refresh the user interface. There are also several user experience changes to plan for.

### Proposed By

* Jody Garnett (GeoCat)
* Stephano Bovio (GeoSolutions)

### Assigned to Release

This proposal is for GeoServer 3.0.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

GeoServer 3 provides opportunity to update the GeoServer User Interface Theme and collect new screen snaps for the documentation. This is due to the large number of changes to the codebase, requiring extensive screen by screen testing and documentation updates.

GeoServer 3 also looks ahead to the change to OGCAPI protcols and adjusting the User Experience with this in mind, for a larger number of smaller services grouped by topic.

## Proposal

Update the user interface implementation, simplifying the `html` to use explicit `geoserver.css` classes that behave in a responsive manner.

Updte the user experience so services are grouped by type.

### Backwards Compatibility

This change is not backwards compatible:

- Plugins that have created wicket pages using the previous html conventions and bootstrap will need to be migrated
- HeaderContribution providing css overrides will need to be updated

## Feedback

An initial proposal was to simplify the html and either use bootstrap or tailwind for page layout. Both of these approaches use somewhat complicated conventions to position divs and establish a layout. History has shown that this is error prone to maintain resulting in the current proposal with clear classes.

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

* [GeoServer 3 User Interface](https://docs.google.com/document/d/1T3N2FCt7xZ7NKmDrj60s5efGhb0J00ysIhqSbadzXxE/edit?usp=sharing)
