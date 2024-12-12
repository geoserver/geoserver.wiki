# GSIP-227 - Content-Security-Policy Headers

## Overview

Introduce content-security-policy headers to block browser use of inline style and inline JavaScript.

### Proposed By

Jody Garnett

### Assigned to Release

This proposal is a quality assurance target to be addressed over the course of several releases.

### State

* [ ] Under Discussion
* [x] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

A consistent theme of "Stored Cross-Site Scripting (XSS)" vulnerabilities being reported consist of an administrator providing content which is then tricked into executing as a JavaScript function. By introducing content-security-policy restrictions we can reduce the severity of this category of problems from Moderate.

<img width="724" alt="image" src="https://github.com/user-attachments/assets/7ed0d18c-f37b-4a13-abd0-53507c01514c">

## Proposal

1. Some of this work has already been started:
   
   * [x] StylePublisher
   * [x] Simple SVG Renderer
   * [x] WMS OpenLayers Format
   * [x] MapML HTML Page
   * [x] GWC Demos Page
   * [x] GWC Seed Form
   * [ ] Wicket

2. Update the developers guide to encourage developers contributing HTML output to follow more secure coding practices:
   
   * [REST Services](https://docs.geoserver.org/latest/en/developer/programming-guide/rest-services/index.html) 
   * [Wicket Development In GeoServer](https://docs.geoserver.org/latest/en/developer/programming-guide/wicket-pages/index.html)

3. Add a configurable content-security-policy header.
   
   The default configuration is fine and all pages are configured to support CSP headers. If you are working with a community module or something that does not yet take these restrictions into account and administrator can add a CSP rule as shown below. The `TestWfsPost` servlet shown below is no longer present in the codebase, so this is only an example.
   
   ![](https://raw.githubusercontent.com/geoserver/geoserver/88d09d27a078536f6e5b000fa0b66a048a85d478/doc/en/user/source/security/images/csp-rule.png)

### Backwards Compatibility

No anticipated impact on backwards compatibility.

Administrator may configure a CSP rule if any problem is encountered with community module or similar.

## Feedback

Confirm with Steve that default functionality is “fine”, and regex is only required if user wants to allow something.

> Steve: Yes, that is correct.

## Voting

Project Steering Committee:

* Alessio Fabiani:
* Andrea Aime: +1
* Ian Turton:
* Jody Garnett: +1
* Jukka Rahkonen: +1
* Kevin Smith: +1
* Simone Giannecchini: +0
* Torben Barsballe: +1
* Nuno Oliveira:
* Peter Smythe: +1

Community support:

* Steve Ikeoka 

## Links

* [How to Set Up a Content Security Policy (CSP)](https://blog.sucuri.net/2023/04/how-to-set-up-a-content-security-policy-csp-in-3-steps.html)
* [[GEOS-11346] Add a configurable Content-Security-Policy header](https://github.com/geoserver/geoserver/pull/7514)
