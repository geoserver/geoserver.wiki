# GSIP 244 - Number of decimals by unit or crs

## Overview

Define output number of decimals by unit or CRS.

### Proposed By

Jody Garnett (GeoCat)

### Assigned to Release

This proposal is for GeoServer 3.1.0.

### State

- [x] Under Discussion
- [ ] In Progress
- [ ] Completed
- [ ] Rejected
- [ ] Deferred

### Motivation

Sharing the number of decimals output setting is inappropriate when a value defined for a CRS in meters is used for CRS84 degrees.

| Decimals | degrees (CRS:84) | meters (EPSG:28992) |
|----------|------------------|---------------------|
| 2        | ~1 km            | 1 cm                |
| 4        | ~11 m            | 0.1 mm              |
| 8        | ~1 mm            | 10 nm               |

This has become painful with OGC API Features, where items default to CRS:84 (unless the client requests a `crs`).

## Proposal

Change **Number of decimals** to a heading in global settings, workspace settings, and layer configuration:

- **Default** (the previous number of decimals field)
- **Override** (text area, by CRS code, authority or unit of measure)

```
degree=8
m=4
28992=2
EPSG=8
CRS84=8
IAU:49900=6
```

<img width="618" height="278" alt="image" src="https://github.com/user-attachments/assets/46384fd4-5c0f-4f26-bab1-f4dec0c7582d" />

Resolution order, the first value found is used:

1. Layer override
2. Workspace or global override
3. Layer default
4. Workspace or global default

Overrides are more specific than defaults, so they are checked first.

### Backwards Compatibility

Override is empty by default, preserving backwards compatibility and precedence:

- Global: Number of decimals
- Workspace: Number of decimals (overrides above)
- Layer: Maximum number of decimals (overrides above)

Override is stored as an addition to the metadata map (in the global, workspace, and feature type configuration) for backwards compatibility.

Notes:

* I double checked, when a request includes several layers the largest number of decimals is used.
* This proposal address Layer `Maximum number of decimals` label which is inconsistent and perhaps misleading.
* Gotcha: We may wish to resolve output format geometry/attribute inconsistency separately (see GeoTools feedback below)

## Feedback

### Clarification

Clarify that this specifically concerns the number of factional decimals (not total number of decimals of a given number)

Yes - added to screen snap.

### Keys

- CRS code: `28992` (EPSG assumed), `CRS84` (also `OGC:CRS84` or `CRS:84`), `IAU:49900`
- Authority, matching any CRS code from that authority: `EPSG`
- Unit of measure of the output CRS, using GeoTools unit labels: `m`, `km`, `degree`, `ft`, `Foot_US`

A CRS code takes precedence over an authority, which takes precedence over a unit of measure.

### Output formats

- WFS GML and GeoJSON output
- OGC API Features items, and collection extent
- CSV output (float attribute values, ignoring layer setting)
- MapML
- WPS GeoJSON PPIO

### Attribute value rounding 

Q: Should attribute value rounding be separate from the geometry coordinate rounding (as they have a different impact on data)?
Presently only CSV text format pay attention to rounding settings.

I would like rounding setting to be configurable for attribute values and I think the user interface proposed is clear as is:
The **Default** value is picked up for CSV output, and the **Override** allows control over geometry coordinates, and is also available for attributes with a `uom`:

* app-schema has `gml:MeasureType` providing a `uom` attribute:  
  ``<app:area uom="m2">1234.5</app:area>.``

Renamed **Per Unit** to **Override** (allowing `EPSG=8` to match any EPSG CRS). Original mock:

<img width="652" height="235" alt="image" src="https://github.com/user-attachments/assets/302a7cc8-6359-482d-b3c7-5308b6ab8ef0" />

### GeoTools

Output formats handle coordinates and numeric outputs inconsistently:

| Format | Geometry | Numeric Attribute |
| ------ | -------- | ----------------- |
| GeoJSON, OGC API Features            | Rounded `GeoJSONBuilder.roundedValue` | Not rounded, normalized      | 
| GML, MapML        | Rounded | not rounded |
| CSV               | Not rounded, wkt full precision | Rounded, global setting only |

No GeoTools change is required for this proposal: GeoServer resolves the number of decimals for the output CRS before calling each encoder.

The attribute inconsistency can be resolved with a GeoTools issue:

- Output formats take the number of decimals as a parameter, or allow `Hints` to be passed in.
- With Geometry respecting Hint, and Attribute value (if it does not have a unit) picking up the default.

### Alternatives Considered

- `user_projections/num_decimals.properties`: other files there define CRS and coordinate operations rather than output settings, cannot be overridden per workspace, require escaping `EPSG\:28992`, and are not managed by web administration or REST API.
- Request parameter: rejected in GEOS-6615, as precision is a service setting rather than a vendor parameter.

## Voting

Project Steering Committee:

- Alessio Fabiani:
- Andrea Aime:
- Ian Turton:
- Jody Garnett:
- Jukka Rahkonen:
- Kevin Smith:
- Simone Giannecchini:
- Torben Barsballe:
- Nuno Oliveira:
- Peter Smythe:

## Links

- [Discourse: GSIP-244: Number of decimals by unit or crs](https://discourse.osgeo.org/t/gsip-244-number-of-decimals-by-unit-or-crs/156194)
- [GEOS-6615](https://osgeo-org.atlassian.net/browse/GEOS-6615) Configuration of 'Number of Decimals' on a per-unit basis
- [GEOT-7016](https://osgeo-org.atlassian.net/browse/GEOT-7016) 'Zero' for "Number of decimals (GML and GeoJSON output)" in Global settings truncates floats in CSV WFS output to integers
- [GEOS-12308](https://osgeo-org.atlassian.net/browse/GEOS-12308) CSV write geometry WKT respecting number of decimals
- [GEOT-8039](https://osgeo-org.atlassian.net/browse/GEOT-8039) Attribute descriptor user data uom for unit of measure, encoded as GML uom
- [GEOS-12307](https://osgeo-org.atlassian.net/browse/GEOS-12307) GeoJSON output support for attribute unit of measure
- PR: [#10394](https://github.com/geoserver/geoserver/pull/10394)