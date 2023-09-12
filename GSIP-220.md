# [GSIP 222 - Revised Security Policy and CVE handling](https://github.com/geoserver/geoserver/wiki/GSIP-220)

## Overview

Fully embraces the GitHub "Private vulnerability reporting" tools to allow the team to provide our own CVE numbers early and often. 

### Proposed By

Jody Garnett (GeoCat BV)

### Assigned to Release

This is a policy change, not associated with a release.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

We have experimented with adding GitHub "Private vulnerability reporting" to our [SECURITY.md](https://github.com/geoserver/geoserver/blob/main/SECURITY.md) policy. This experiment has provided the team with tools to manage our own CVE numbers.

We have recently come into conflict with security researchers and national cyber security departments with policies designed to *hold unresponsive vendors to account*. 

This proposal is a response:

* To provide security researchers with a CVE number, so they do not call out to national cyber security departments
* To provide national cyber security departments with a CVE number, to avoid duplicate CVE numbers which we cannot manage

## Proposal

1. Create private security vulnerabilities for out outstanding list of known issues

2. When contacted by an external party on geoserver-security email list:
   
   * Engage as normal to determine if the issue is reproducible, access vulnerability.
        
   * For known issues we can provide the exsiting CVE, indicate the assessment.

   * For new issues we can work with reporter, and create a CVE.
   
   * The policy of working with the geoserver-security volunteers remains steadfast.

     Especially with respect to mitigation and scheduling a fix we need to gather interested parties,
     including the reporter, with time/resources to address the issue.

     Reporters expecting a vendor relationship are invited to contact our service providers (who are very nice).

3. When creating a draft "private vulnerability reporting":
   
   * Invite the reporter
   * Request a CVE from GitHub. his requires an external review as they check that the details are complete

   * Assign a placeholder Jira with vulnerability category. Mentioning the CVE is fine, even if it is not yet public it shows up in the database as reserverd.

4. When a mitigation is available in the docs, or a patch is available in the stable / maintenance versions.
   
   The vulnerability report can be announced, and shared with a blog post.
   
   Release announcements automatically get a "Security vulnerability" section for placeholder Jira tickets, these
   can be revised with more details now that. 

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

## Links

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/GSIP-1234-discussion-tt5135281.html)
* [Pull Request 123](https://github.com/geoserver/geoserver/pull/123)
* [GeoTools / GeoServer Meeting 2019-03-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2019-03-02-tt5142734.html)