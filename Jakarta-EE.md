Jakarta EE is the latest version of the "enterprise edition" API defining what it means for GeoServer to be a web application. The previous JavaEE standard has transition from Oracle to the Eclipse Foundation resulting in the new name. While this is a win for open-source and vendor neutral governance - it provides some work for GeoServer to make the transition.

Here are the major updates required:

1. Spring 6
2. Spring Security 6
3. Wicket 10
4. Java 17
5. ImageN 1.0 (replacing JAI)
4. JakartaEE 10
5. Tomcat 10.1
6. Jetty 12

This page gathers notes on what work will be required to migrate to Jakarta EE. When we have an opportunity to make this transition this page will be used as reference material for one or more proposals.

Reference:

* https://jakarta.ee
* https://www.baeldung.com/java-enterprise-evolution

# Java Runtime Environment

Java 8 has been used up until GeoServer 2.23. Java 11 is used for GeoServer 2.23 onward.

To complete this activity we need to update to Java 17 minimum.

Updating Java has generally been okay, however increased module restrictions will mean that we can no longer use the Java Advanced Imaging jars as provided (which make use of javax namespace as former Java plugins).

# Enterprise Edition

The enterprise edition interfaces are responsible for concepts such as Servlet and Web Archive (WAR):

* Servlet 6

Our choice of EE is driven by spring-framework support below.

# Spring Framework

The spring framework is used for the internal wiring of GeoServer, bridging from Enterprise Edition concepts like Servlet to services provided by GeoServer.

## spring-core

* spring-core 5 (Java 8 / J2EE) GeoServer 2.23 and earlier
* spring-core 6 (Java 17 / JakartaEE 10 / Servlet 6)

Reference:

* https://spring.io/blog/2022/11/16/spring-framework-6-0-goes-ga

## spring-security

Spring-security library is driven by choice of spring-core above.

## spring-security-oauth replacement

This plugin is no longer provided, with the functionality being folded into spring-security above. However the replacement is not drop-in compatible and is far more locked down with final classes.

The GeoServer Oauth modules will need to be rewritten to target the new API.

## spring-security-keycloak replacement

Spring security keycloak plugin is no longer provided, with OAuth being recommended replacement between GeoServer and Keycloak.

The associated GeoServer module will need to be removed, and integration testing with keycloak covered as part of the replacement of spring-security-oauth above.

# Wicket 10

Reference: https://cwiki.apache.org/confluence/display/WICKET/Migration+to+Wicket+10.0

# commons-file upload

Reference: https://issues.apache.org/jira/projects/FILEUPLOAD/issues/FILEUPLOAD-349

# wiremock version 3 update

Used for tests, will require version 3, yet to be released.

# charts replacement

The charts module is based on Eastwood which is no longer supported (and thus not going to make the transition to JakartaEE).

# ImageN

ImageN is a migration of Java Advanced Imaging to vendor neutral governance at the Eclipse Foundation. It has not reached version 1.x and would need to be completed as part of this activity.

This is required for Java 17 compatibility (as Java Advanced Imaging can no longer be used).

Reference:

* https://eclipse.github.io/imagen/

# Application Servers

## Tomcat

GeoServer supports and recommends Tomcat as a good choice for production use; providing examples in our documentation of how this application server can be configured to deploy GeoServer.

* Tomcat 8.5: (Servlet 3.1 / Java EE / March 2024 EOL) GeoServer 2.23 and earlier 
* Tomcat 9.0: (Servlet 4 / Java EE 8 platform) GeoServer 2.23 and earlier
* Tomcat 10: (Servlet 5 / JakartaEE 9)
* Tomcat 10.1: (Servlet 6 / JakartaEE 10) 

Reference:

* https://github.com/apache/tomcat-jakartaee-migration
* https://stackoverflow.com/questions/75475861/will-geoserver-run-over-tomcat-10-x
* https://tomcat.apache.org/whichversion.html

## Jetty

Jetty is another great application server with GeoServer uses for our binary download.

* Jetty 5: GeoServer 2.23 and earlier
* Jetty 12.0.x: (Servlet 6 / JakartaEE 10 / Java 17+)

Reference:

* https://www.eclipse.org/jetty/

## Glassfish

Glassfish is the reference implementation of J2EE / JavaEE / JakarataEE. 

* Glassfish 5: J2EE8/JDK8: Up until GeoServer 2.22.x
* Glassfish 6: Jakarta 9.1 / JDK11

