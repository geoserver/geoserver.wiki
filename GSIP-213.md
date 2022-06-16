# GSIP 213 GUI CSS Cleanup

## Overview

This proposal uses `div` elements for page layout along with clear classnames to identify page contents for css styling.

### Proposed By

Michel, Jody

### Assigned to Release

This proposal is for GeoServer 2.22 series.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

Our html templates use `li` elements for page layouts along with the occasional hardcoded styles to try and make things look okay. The list of css glitches is long and varied and represents an opportunity for improvement.

* clean dom structure
* modern css styles
* transition blueprint with bootstrap

## Proposal

1. Review each `html` template and simplify, clean up, and clearly identify with classnames for css styling.

2. Review existing css styles:
   
   * `geoserver.css`
   * `blueprint.css`
   
   Refactor to target cleaned up pages:
  
   * `bootstrap-utilities.css` 
   * `geoserver-theme.css` - isolate fonts, icons, colors
   * `geoserver-ng.css` - support cleaned up pages
   * `geoserver.css` - support community modules during transition
   * `blueprint.css` - support community modules during transition

3. The ``geoserver.css`` left with cruft which we seek to deprecate (such as use of ``blueprint.css``).

4. The introduction of ``bootstrap-utilities.css`` for common constructs such as spacing (`padding`,`margin`,...).
   
   This is used to replace the hardcoded margins found in our html templates.
   ```html
   <fieldset style="margin-top: 1em;">
   ```

   Using ``bootstrap-utilities.css``:
   ```html
   <fieldset class="mb-1">
   ```

6. Remove ``geoserver.css`` root stylings, and introduce ``bootstrap.css``

7. Add a QA check to ensure html files do not include `style=` to prevent regression after this improvement is made.

### Backwards Compatibility

Existing geoserver themes will be broken after this change; however the result will be such an improvement that we will be forgiven.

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


## Example

The about page is a good example with excellent use of `<fieldset>` and `<legend>`.

### Before

`about.html` before illustrating use of `<ul>` and `<li>` to establish visual page structure:

```html
<html>
  <body>
    <wicket:extend>
    <div>
     <form>
     <ul>
       <li>
         <fieldset style="margin-top: 1em;">
           <legend>
             <span><wicket:message key="buildInformation">Build Information</wicket:message></span>
           </legend>
           <ul>
             <li>
               <label for="version"><wicket:message key="geoserverVersion">Version</wicket:message></label>
               <span id="version"><wicket:message key="version"></wicket:message></span>
             </li>
             <li>
               <label for="buildRevision"><wicket:message key="gitRevision">Git Revision</wicket:message></label>
               <span id="buildRevision"><wicket:message key="build.revision"></wicket:message></span>
             </li>
             <li>
               <label for="buildDate"><wicket:message key="buildDate">Build Date</wicket:message></label>
               <span id="buildDate"><wicket:message key="build.date"></wicket:message></span>
             </li>
             <li>
               <label for="geotoolsInfo"><wicket:message key="geotoolsVersion">GeoTools Version</wicket:message></label>
               <span id="geotoolsInfo">
                 <span wicket:id="geotoolsVersion"></span> (rev <span wicket:id="geotoolsRevision"></span>)
               </span>
             </li>
             <li>
               <label for="geowebcacheInfo"><wicket:message key="geowebcacheVersion">GeoWebCache Version</wicket:message></label>
               <span id="geotoolsInfo">
                 <span wicket:id="geowebcacheVersion"></span> (rev <span wicket:id="geowebcacheRevision"></span>)
               </span>
             </li>
           </ul>
         </fieldset>
       </li>
       <li>
         <fieldset>
           <legend><span><wicket:message key="moreInformation">More Information</wicket:message></span></legend>
           <p style="margin-top: 1em;">
             <wicket:message key="introduction"></wicket:message>
           </p>
           <p>
             <wicket:message key="information"></wicket:message>           
             <ul>
               <li><wicket:message key="informationAbout"></wicket:message></li>
               <li><wicket:message key="informationData"></wicket:message></li>
               <li><wicket:message key="informationService"></wicket:message></li>
               <li><wicket:message key="informationSettings"></wicket:message></li>
               <li><wicket:message key="informationTile"></wicket:message></li>
               <li><wicket:message key="informationSecurity"></wicket:message></li>
               <li><wicket:message key="informationDemos"></wicket:message></li>
             </ul>
           </p>
           <p>
             <wicket:message key="usefulLinks"></wicket:message>
           </p>
             <ul style="margin-left: 2em;">
              <li>
                <a href="http://docs.geoserver.org"><wicket:message key="documentation">Documentation</wicket:message></a>
              </li>
              <li>
                <a href="https://github.com/geoserver/geoserver/wiki"><wicket:message key="wiki">Wiki</wicket:message></a>
              </li>
              <li>
                <a href="https://osgeo-org.atlassian.net/projects/GEOS"><wicket:message key="bugTracker">Bug Tracker</wicket:message></a>
              </li>
              <!-- The user map is not there, uncomment when we have some 
              <li>
                <a href="http://users.geoserver.org/"><wicket:message key="userMap">User Map</wicket:message></a>
              </li>
               -->
            </ul>
         </fieldset>
       </li>
     </ul>
     </form>
    </div>
    </wicket:extend>
  </body>
</html>
```

This is supported by use of `geosever.css` styling:

```css
legend span { 
position: absolute;
width: 29.2em;
top: -1.5em;
left: 0;
}

legend a {
position: absolute;
top: -1.5em;
right: 1px;
}
```

### After

`about.html` after (note the use of `<li>` is maintained when actually representing a list):

```html
<html>
  <body>
    <wicket:extend>
      <form>
       <fieldset class="mb-1">
         <legend>
           <wicket:message key="buildInformation">Build Information</wicket:message>
         </legend>
         <ul>
           <li>
             <label for="version"><wicket:message key="geoserverVersion">Version</wicket:message></label>
             <span id="version"><wicket:message key="version"></wicket:message></span>
           </li>
           <li>
             <label for="buildRevision"><wicket:message key="gitRevision">Git Revision</wicket:message></label>
             <span id="buildRevision"><wicket:message key="build.revision"></wicket:message></span>
           </li>
           <li>
             <label for="buildDate"><wicket:message key="buildDate">Build Date</wicket:message></label>
             <span id="buildDate"><wicket:message key="build.date"></wicket:message></span>
           </li>
           <li>
             <label for="geotoolsInfo"><wicket:message key="geotoolsVersion">GeoTools Version</wicket:message></label>
             <span id="geotoolsInfo">
               <span wicket:id="geotoolsVersion"></span> (rev <span wicket:id="geotoolsRevision"></span>)
             </span>
           </li>
           <li>
             <label for="geowebcacheInfo"><wicket:message key="geowebcacheVersion">GeoWebCache Version</wicket:message></label>
             <span id="geotoolsInfo">
               <span wicket:id="geowebcacheVersion"></span> (rev <span wicket:id="geowebcacheRevision"></span>)
             </span>
           </li>
         </ul>
       </fieldset>
       <fieldset>
           <legend><wicket:message key="moreInformation">More Information</wicket:message></legend>
           <p>
             <wicket:message key="introduction"></wicket:message>
           </p>
           <p>
             <wicket:message key="information"></wicket:message>
             <ul>
               <li><wicket:message key="informationAbout"></wicket:message></li>
               <li><wicket:message key="informationData"></wicket:message></li>
               <li><wicket:message key="informationService"></wicket:message></li>
               <li><wicket:message key="informationSettings"></wicket:message></li>
               <li><wicket:message key="informationTile"></wicket:message></li>
               <li><wicket:message key="informationSecurity"></wicket:message></li>
               <li><wicket:message key="informationDemos"></wicket:message></li>
             </ul>
           </p>
           <p>
             <wicket:message key="usefulLinks"></wicket:message>
           </p>
             <ul>
              <li>
                <a href="http://docs.geoserver.org"><wicket:message key="documentation">Documentation</wicket:message></a>
              </li>
              <li>
                <a href="https://github.com/geoserver/geoserver/wiki"><wicket:message key="wiki">Wiki</wicket:message></a>
              </li>
              <li>
                <a href="https://osgeo-org.atlassian.net/projects/GEOS"><wicket:message key="bugTracker">Bug Tracker</wicket:message></a>
              </li>
            </ul>
         </fieldset>
      </form>
    </wicket:extend>
  </body>
</html>
```

This is supported by use of `geosever-ng.css` styling and `bootstrap-utilities.css`.

```css
.mb-1 {
  margin-bottom: 0.25rem !important;
}
```

By using `bootstrap-utilities.css` in isolation we are getting set for transition from "blueprint" to "bootstrap".