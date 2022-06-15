# GSIP 213 CSS Cleanup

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

Our html templates use `li` elements for page layouts along with the occasional hardcoded styles to try and make things look okay. This list of odd css glitches is long and varied and represents an opportunity for improvement.

* clean dom structure
* modern css styles

## Proposal

1. Review each `html` template and simplify, clean up, and clearly identify with classnames for styling.

2. Introduce `geoserver-ng.css` css that that targets these new pages

3. Refactor `geoserver.css` splitting out fonts, icons, colors into `geoserver-common.css`

   The `geoserver.css` file would be left with cruft which we seek to replace such as `blueprint.css`.

4. Introduce `bootstrap-utilities.css` for common constructs such as spacing (`padding`,`margin`,...).
   
   This is used to replace the hardcoded margins found in our html templates.

5. Remove `geoserver.css` and `blueprint.css` when no longer in use by any html fragment.

6. Introduce `bootstrap` now that there is no conflict with `geoserver.css` root styling.

### Backwards Compatibility

Existing geoserver themes will be broken after this change.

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