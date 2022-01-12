Follow up to [[CITE Test Upgrade]], with testing in place we can now work on passing CITE tests and restoring certification.

## CITE Code Sprint

* Initial focus on passing build jobs above

  * WCS 1.0
  * WCS 1.1
  * WFS 1.0
  * WFS 1.1
  * WMS 1.1
  * WMS 1.3

* Add new test that we are missing

  * WFS 2.0 - passed in isolation
  * WCS 2.0
  * CSW
  * WMTS 1.0 - passed in isolation
  * WPS 1.0
  * Maybe GML and KML and GeoPackage

* OGC Certification

  * Submit required paperwork, and test results, update website

* Optional: Reference Implementation 
  
  * Stand up a reference server for OGC to use (if OSGeo or OGC provide hardware) with one test per workspace/virtual service?  
  * If we have the docker images already this may be an easy win
  
  Keep in mind the resulting service is not a good demo of GeoServer capabilities and is only useful for certification process.

  Unclear how to "reset" the data sources after WFS Transaction test modifications.