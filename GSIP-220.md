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

However there are reports we do not control: https://github.com/advisories?query=geoserver 

We have recently come into conflict with security researchers and national cyber security departments with policies designed to *hold unresponsive vendors to account*.

This proposal is a response:

* To provide security researchers with a CVE number, so they do not call out to national cyber security departments
* To provide national cyber security departments with a CVE number, to avoid duplicate CVE numbers which we cannot manage

## Proposal

1. Create "private security vulnerabilities" for our outstanding list of known issues:
   
   * "GHSA-cqpc-x2c6-2gmf" created for geoserver-security#9

2. When contacted by an external party on geoserver-security email list:
   
   * Engage as normal to determine if the issue is reproducible, access vulnerability.
        
   * For known issues we can provide the exsiting CVE, indicate the assessment.

   * For new issues we can work with reporter, and create a CVE.
   
   * The policy of working with the geoserver-security volunteers remains steadfast.

     Especially with respect to mitigation and scheduling a fix we need to gather interested parties,
     including the reporter, with time/resources to address the issue.

     Reporters expecting a vendor relationship are invited to contact our service providers (who are very nice).

#### Private vulnerability reporting

1. When creating a draft "private vulnerability reporting" the reporter is invited to participate, and given credit for the report.
   
   <img width="892" alt="image" src="https://github.com/geoserver/geoserver/assets/629681/0b9b5a4e-0ddc-4a9e-afc4-27a396861023">

2. Request a CVE from GitHub. This requires an external review as they check that the details are complete.
     
   The report "GHSA-cqpc-x2c6-2gmf" has been assigned [CVE-2023-41339](https://cve.report/CVE-2023-41339) and is shown as "not yet published".

   <img width="735" alt="image" src="https://github.com/geoserver/geoserver/assets/629681/833289ef-d39f-471d-8ded-86a22760c7e3">

3. Assign a placeholder Jira with vulnerability category. Mentioning the CVE is fine, even if it is not yet public it shows up in the database as reserved.
     
   The jira issue [GEOS-11121](https://osgeo-org.atlassian.net/browse/GEOS-11121) ticket is created for CVE-2023-41339.

   <img width="627" alt="image" src="https://github.com/geoserver/geoserver/assets/629681/e0e96507-f217-4b85-991b-d8a9891b18d0">

4. When making a release announcement including a fix, even a documentation mitigation.

   Release announcements automatically get a "Security vulnerability" section for placeholder Jira tickets,
   this would list CVE numbers indicating a fix is included but not provide any details.

   <img width="824" alt="image" src="https://github.com/geoserver/geoserver/assets/629681/ea1be474-32d3-4a4b-a11d-fa2c0852b1fb">
   
   Any concerned parties can volunteer on the geoserver-security email list, or arrange a vendor relationship with a service provider.
  
5. When a mitigation is available in the docs, or a patch is available, for BOTH the stable / maintenance versions.
   
   The vulnerability can be published, filling in the CVE with details.

   <img width="777" alt="image" src="https://github.com/geoserver/geoserver/assets/629681/0ff0ac4e-122b-44ba-b205-cbd582674e4e">

6. Optional: If statement is warranted, an appropriate blog post can be published.
   
   An example is our statement on. [Jiffle and GeoTools RCE vulnerabilities](https://geoserver.org/vulnerability/2022/04/11/geoserver-2-jiffle-jndi-rce.html).
 
7. The prior release announcements can be updated, with a description to go along with the CVE number. Take care to thank the initial reporter. 

   <img width="827" alt="image" src="https://github.com/geoserver/geoserver/assets/629681/d0cf1cdd-aeb4-4ea0-b51a-ba0997ddc084">

#### Publicly reported issue

When a national agency or similar has already reported a vulnerability publicly:

1. Locate the issue on https://github.com/advisories?query=geoserver
   
   CVE-2023-35042 example: https://github.com/advisories/GHSA-59x6-g4jr-4hxc 

2. Create a pull request to revise the issue with useful details such as:
   
   * maven
   * org.geoserver
   * version

   CVE-2023-35042 example: https://github.com/github/advisory-database/pull/2721

3. Optional: Work with original agency to try and revise their record:
   
   A request to mark [CVE-2023-35042](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-35042) as duplicate came out as:
    
   > **[DISPUTED]** GeoServer 2, in some configurations, allows remote attackers to execute arbitrary code via
   > java.lang.Runtime.getRuntime().exec in wps:LiteralData within a wps:Execute request,   as exploited in
   > the wild in June 2023. NOTE: the vendor states that they are unable to reproduce this in any version.
   
   This is the opposite of controlling the message.

### Backwards Compatibility

This reflects our existing security policy, especially with respect to the expectation for community participation.

## Feedback

Withheld. 

## Voting

Project Steering Committee:

* Alessio Fabiani:
* Andrea Aime:
* Ian Turton:
* Jody Garnett: +1 initial motion
* Jukka Rahkonen:
* Kevin Smith:
* Simone Giannecchini:
* Torben Barsballe:
* Nuno Oliveira:

## Links

* https://github.com/geoserver/geoserver/blob/main/SECURITY.md
