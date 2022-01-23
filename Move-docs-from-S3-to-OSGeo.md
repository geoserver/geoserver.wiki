As a follow up to [[Migrate to OSGeo Infrastructure]] we have our docs.geoserver.org website, presently hosted on S3 by www.planet.com .

This activity requires:

1. OSGeo hosting location:

   * [#2640 docs.geoserver.org website request](https://trac.osgeo.org/osgeo/ticket/2640)
   * [#2642 geowebcache.org website request](https://trac.osgeo.org/osgeo/ticket/2642)

   Simple website hosting has been requested, similar to how geotools.org is managed from Jenkins. Services have been setup but have not been verified.

3. Update Jenkins jobs to publish to docs.geoserver.org and geowebache.org to osgeo infrastructure above.
   
   The existing geotools workflow can adapted for use.

4. Decide if prior documentation should be available, or only *latest*, *stable* and *maintenance*.
   
   If required prior documentation can be downloaded from source forge and unpacked into position.

5. Update docs.geoserver.org domain, managed by request to www.planet.com staff.
  
   It is difficult to determine who to contact, prior communication has been ineffectual.

   See [#2461 transfer of domains from planet.federal.com](https://trac.osgeo.org/osgeo/ticket/2416).
 