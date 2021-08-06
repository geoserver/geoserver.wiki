# GSIP 204 - Rendering pre-process Mark Factories extension point

## Overview

### Proposed By

Fernando Mino

### Assigned to Release

This proposal is for GeoServer 2.21-beta, 2.20.1, 2.19.3.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation
We found on some deployments GeoServer WKT evaluation starts with SVG instead GeoTools core ones.

### Tomcat 8+ class loading order changed
From https://www.xspdf.com/resolution/50039947.html
```Order of loading jar files from lib directory, Like many of the issues that trouble new Tomcat users, this problem is usually quite easy WEB-INF/classes and WEB-INF/lib, respectively and in that order. In previous versions of Tomcat, the classloader hierarchy worked a little differently. A classloader for Apache Tomcat 8 which loads the jars of WEB-INF lib in alphabetical order. Prior to version 8, Apache Tomcat loaded the jars of the WEB-INF lib directory in alphabetical order. Starting with version 8, the order is not predictable anymore and can lead to erratic behaviors, especially when deploying applications in a clustered environment.```
                                                                                    
Due to tomcat 8+ random class loading order, on some environments we have for every feature the SVGMarkFactory is tried to execute before the Geotools core ones:
```SVGMarkFactory.getShape(Graphics2D, Expression, Feature)```
    
Take into account the issue randomly happens by tomcat installation/deployment basis.  That's why sometimes it happens after a redeployment.

### The SVG check is slow.
We did a performance improvement before for URL converter code, but anyway SVG WKT parsing check and exception handling is expensive for lots of features in the rendering phase.
We don't have, currently, a way to handle the factories order or execution allow rules in GeoServer.  That's why we are proposing this configuration enhacement.

## Proposal
### GeoTools Rendering extension point.
This is on discussion stage at GeoTools community.
We want to create a Geotools extension point to process, order and filter MarkFactory extension [in the code line where the Mark Factories are loaded](https://github.com/geotools/geotools/blob/2c0f22f0a5a13885aa1d85faa6f715ea87f3c90e/modules/library/render/src/main/java/org/geotools/renderer/style/SLDStyleFactory.java#L1362).

The extension point on Geotools side will use the Java Service Provider Interface and will load registered implementation of the ```MarkFactoriesProcessor``` interface and execute them in the ```priority()``` order.

The MarkFactoriesProcessor interface will be coded in this example:
```java
public interface MarkFactoriesProcessor {

    Iterator<MarkFactory> processFactories(Iterator<MarkFactory> factories);

    int priority();

}
```

### GeoServer implementation

GeoServer will implement ```MarkFactoriesProcessor``` interface with a class named ```AllowedMarkFactoriesProcessor```.
This SPI registered implementation will take care of the workspace level configured allowed Mark Factories and their execution order in base to the per-workspace configuration.  
This Mark Factories order configuration will be stored on the workspace-level WMS settings.  The UI component to handle it (the include-exclude list panels) will work in the WMS main configuration page, allowing to store the per-workspace configuration.

Mark factories selection UI component example:
![](https://raw.githubusercontent.com/fernandor777/files/master/markfactories.png)

### Backwards Compatibility
This extension will maintain backward compatibility with previous versions GeoServer setups, since if no custom configuration is found, the mark factories will be returned as found.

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


