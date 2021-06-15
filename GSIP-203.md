# GSIP 203 - Internationalization for title and abstract

## Overview

Add ability to internationalize title and abstract/description in layers, layer groups and service descriptions,
use it in OGC Capabilities documents, based on OWS commons AcceptLanguages parameter, as well as INSPIRE's ``LANGUAGE`` parameter.

### Proposed By

Andrea Aime

### Assigned to Release

This proposal funding is bound to backport ability on GeoServer 2.19 and 2.18.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

Several services need multi-language support, be it because they are meant for an international audience, or because the target users are from a country speaking multiple languages. 
Currently GeoServer is able to generate legends in multiple languages, this proposal expands it to capabilities documents. 
Further work will also extend GetMap support, but that does not require a API change, so it's not dicussed here.

## Proposal

### Configuration changes

We want to add multi-language support to GeoServer without breaking users that do not need this capability, and retain ability to backport the changes. As a result, a direct change to the data type returned by the ``title``, ``abstract`` and ``description`` properties is un-advisable, as it would be an API break and change the representation of resources in the REST API.

We are poposing instead to add parallel properties, ``internationalTitle``, ``internationalAbstract`` and ``internationalDescription``, all of ``InternationalString`` type, that would be populated only when using i18n support. In case only the internationalized property is available, ``getTitle``/``getAbstract`` properties would return the internationalized default language value.
The international properties would do the same in the symmetric situation.

``GrowableInternationalString`` will be used as the actual implementation, with a dedicated XStream converter producing a representation like the following one, using the ISO ``lang`` as the key.

```xml
<internationalTitle>
  <en>My title<en>
  <fr>Mon titre<fr>
  <it>Il mio titolo</it>
</internationalTitle>
```

GUI wise, the layer, layer group and service pages will get a new international string capable editor, which the interested users will opt-in into.

![](https://github.com/aaime/images/blob/master/i18n%20editor.png)

### Service changes

The capabilities generator of major OGC esrvi

### Backwards Compatibility

As the properties have been added as sidecars, there should not be any backwards compatibility concern, nor should they concern users not using this capability.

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
