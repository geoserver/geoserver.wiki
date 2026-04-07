# GSIP 238 - UI / UX Refresh

## Overview

As part of GeoServer 3 activity we have the opportunity refresh the user interface to address feedback on usability and maintainability. 
There are also several user experience challenges to address.

### Proposed By

* Jody Garnett (GeoCat)
* Stefano Bovio (GeoSolutions)

### Assigned to Release

This proposal is for GeoServer 3.0.

### State

* [x] Under Discussion
* [x] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

GeoServer 3 provides opportunity to update the GeoServer User Interface and collect new screen snaps for the documentation. This is due to the large number of changes to the codebase, requiring extensive screen by screen testing and documentation updates.

User experience:

* Planning for user experience changes ahead of an influx of OGCAPI protocols.

* Responsive layout to better take advantage of screen real estate, use from a phone or tablet.

* Request for a more modern application with search.

Address theme layout limitations, and hard to maintain:

* Use of tables for layout

* Use of nested html `<li>` lists to provide page layout: [ContactPanel.html](https://github.com/geoserver/geoserver/blob/2.28.x/src/web/core/src/main/java/org/geoserver/web/admin/ContactPanel.html)

  ```html
  <form wicket:id="form">
    <h3><span><wicket:message key="ogcServices">OGC Services</wicket:message></span></h3>
    <fieldset>
      <legend><span><wicket:message key="serviceSettings">Services Settings</wicket:message></span></legend>
      <ul>
        <li>
          <label for="proxyBaseUrl"><wicket:message key="proxyBaseUrl">Proxy Base URL</wicket:message></label>
          <input id="proxyBaseUrl" class="field text" type="text" wicket:id="proxyBaseUrl" />
        </li>
  ```

* Longstanding use of bootstrap from Internet Explorer Era until now. This has been supplemented by extensive tweaks and customization captured in [geoserver.css](https://github.com/geoserver/geoserver/blob/2.28.x/src/extension/ogcapi/ogcapi-core/src/main/resources/apicss/geoserver.css).

## Proposal

### User experience changes

* Responsive UI with Global top menus  
  The existing menu structure is preserved along the top of the screen.

  <img width="401" height="92" alt="image" src="https://github.com/user-attachments/assets/520863eb-7714-449b-a058-fb029cd67ddb" />

  Login and Language drop down, providing more space for these interactions without complicating every page.

  <img width="407" height="83" alt="image" src="https://github.com/user-attachments/assets/0fe3532c-c5ed-4f1c-906b-9d0cc8cfb39d" />

  When screen is narrow the top-level menus are presented as drop down:
    
  <img width="352" height="177" alt="image" src="https://github.com/user-attachments/assets/1966769a-3cf2-4b68-bb8c-0ecdac10e636" />

* Publication  
  Make room for OGCAPI services, arrange publication by service type, using tabs for each protocol support.  
  
  <img width="401" height="80" alt="image" src="https://github.com/user-attachments/assets/249dd2f7-43ac-4a77-a474-1d6fbfcd6f3d" />

* Open Layers Preview  
  Responsive design, adjusting for full screenuse. This also makes room for the increasing number of display options.

  <img width="700" height="362" alt="image" src="https://github.com/user-attachments/assets/b6923205-6982-4a8d-93bf-97101ad009e6" />

* Context driven  
  Based on **strong feedback below** this proposal is being extended for a **fundamental user experience change**.

  * Search for a workspace or layer to establish context
  * Page content reflects reflects context
  * Easy access to context actions
  * New menu
    
  Use interactive breadcrumbs to show current context at the top of the page, with a context menu to place actions close at hand.  
  Video showing main interactions between search, workspaces tree and interactive breadcrumbs.

  https://github.com/user-attachments/assets/9b2a2849-2aba-42b1-99a3-87f2843b77b7

### Theme changes

* Theme: Visual Guidance
  
  * Keep the look professional and restrained (this is an admin console)
  * Modernize layout and interaction patterns where feasible
  * Support smaller screens (responsive design)
  * Reduce unused space

* Theme: Maintainability  
  Update the user interface implementation, simplifying the `html` to use explicit `geoserver.css` classes that behave in a responsive manner.

  ```html
  <form wicket:id="form">
    <h3><span><wicket:message key="ogcServices">OGC Services</wicket:message></span></h3>
    <fieldset>
      <legend><span><wicket:message key="serviceSettings">Services Settings</wicket:message></span></legend>
      <div class="gs-unordered-list-class">
        <div class="gs-list-item-class">
          <label for="proxyBaseUrl"><wicket:message key="proxyBaseUrl">Proxy Base URL</wicket:message></label>
          <input id="proxyBaseUrl" class="field" type="text" wicket:id="proxyBaseUrl" />
        </div>
  ```

  The `div` classes do not inherit layout from `li`. This places layout under `css` control which helps
  provide flexibility as we refactor to a responsive layout.

* Theme: SVG Icons  
  The existing [geosilk icon](https://github.com/planetfederal/geosilk) are low resolution, rework as SVG icons.

  
  <img width="234" height="247" alt="image" src="https://github.com/user-attachments/assets/fb6a0bcd-bf8d-401c-8a46-cb277b1034e7" />


### Backwards Compatibility

This change does not affect backwards compatibility for end-users, data directory additions are additive.

Theme changes are not backwards compatible for developers:

- Plugins that have created wicket pages using the previous html conventions and bootstrap will need to be migrated
- HeaderContribution providing css overrides will need to be updated

## Feedback

> **CAUTION**
>
> Private feedback very strong both with **GeoServer is confusing change everything** and **GeoServer is is stable change nothing** 😆
> 
> The priority with GSIP 238 is updating the user interface theme for maintainability (given our team size), and planning for growth given transition to OGCAPI Services. Future work, funding and proposals are welcome on improving user experience in other areas.

Discussion and feedback:

* [[Geoserver-devel]: Some thoughts on a layer preview page update](https://discourse.osgeo.org/t/geoserver-devel-some-thoughts-on-a-layer-preview-page-update/109625)

* [[GSIP 202]]: Illustrates the idea of updating the welcome page based on context (to better make virtual web services visible to the public, rather than asking people to hand edit URLs).

* Initial private feedback was *robustly negative* with folks expecting ***a lot more***!
  
  > **CAUTION**
  >
  > This GSIP-238 proposal states clearly that GS3 anticipated minor improvements to theme maintainability, and some urgent improvements to publication (to make room for OGCAPI services over the lifespan of GeoServer 3 version).
  
  Still we are taking this feedback to heart, and will try and **update this proposal with a fundamental user experience change**.
  Similar to [[GSIP 202]] taking the idea of "context" and making it available to all pages, rather than just the welcome page.
  
  We still **strongly need to temper expectations** as March is late in the project update cycle for such a change. We have 2-3 weeks
  before documentation begins in earnest ahead April 15th GeoServer 3.0 release date.  If successful the user-experience change will
  be there to affect navigation, and additional pages can be made "context aware" over subsequent releases.

* Bootstrap and Tailwind Considered

  Initial research focused on simpling the html and either use bootstrap `<div class=”c-6”>` or tailwind `<div class=”w-[100px]”>` for page layout. Both of these approaches use somewhat complicated conventions to position `div` elements to establish a layout. Project experience with bootstrap has shown that this is error prone to maintain resulting in the current proposal with clear classes.

  Tailwind precompile step requires access to `html` content to generate a minimal `css`. GeoServer extensions and community modules also provide `html`, we do not have complete access to the `html` content until application startup.

## Voting

Project Steering Committee:

* Alessio Fabiani: +1
* Andrea Aime: +1
* Ian Turton: +1 (Though since the work is now done this seems redundant)
* Jody Garnett: +1 Initial Motion
* Jukka Rahkonen: +1
* Kevin Smith: +1
* Simone Giannecchini:
* Torben Barsballe: +1
* Nuno Oliveira: +1
* Peter Smythe: +1

Community support:

* Stefano Bovio: +1 Initial Motion

## Progress and Planning

1. Theme: Mid March
   The `gs3-theme` branch merge to `main` when this proposal is approved.
   This will allow documentation to be updated and screen snaps to be taken of the new
   form layout.

2. Context: Start of April
   Introduce the context search, breadcrumbs, and context menu.
   Allowing the entire page to be documented.
 
3. Pages: June 15
   Making individual pages, such as Stores and Layers, filter by context will
   need to wait for the next release. This change will make them easier to use,
   but not affect how they function.

## Links

* [GSIP-238: UI / UX Refresh](https://discourse.osgeo.org/t/gsip-238-ui-ux-refresh/152656) (Discourse)
* [[Geoserver-devel] Some thoughts on a layer preview page update](https://discourse.osgeo.org/t/geoserver-devel-some-thoughts-on-a-layer-preview-page-update/109625)
* [GEOS-12063](https://osgeo-org.atlassian.net/browse/GEOS-12063)
* https://github.com/geoserver/geoserver/pull/9163
* [GeoServer 3 User Interface](https://docs.google.com/document/d/1T3N2FCt7xZ7NKmDrj60s5efGhb0J00ysIhqSbadzXxE/edit?usp=sharing)
