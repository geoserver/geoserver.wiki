# GSIP 201 - Cloud Native GeoServer Project Donation

## Overview

[Camptocamp](https://www.camptocamp.com) has developed a project called "Cloud Native GeoServer" that splits *GeoServer* functionalities into individually deployable components of a microservices-based architecture, and wants to donate it to the OsGeo Foundation under the umbrella of GeoServer's github organization.

The project was intended to be donated to the community from its inception. 
Camptocamp is going to keep using for the current and other customers, which in the short term will provide resourcing both for maintenance and continued development.

The donation comes in the spirit that it'll be useful to other parties and in the hope of establishing a healthy relationship with the community, feeding on GeoServer, and contributing back to the upstream project.

Current project links:

- Github project: https://github.com/camptocamp/geoserver-cloud
- Documentation site: https://camptocamp.github.io/geoserver-cloud
- Releases: https://github.com/camptocamp/geoserver-cloud/releases

As it currently stands, version `0.2.1` has been released, and out-of-the-box allows to launch a local cluster with docker-compose as a simple way to get started up.

The project is being used in production since version `0.1.0`. Past that prototype phase, the project has been deemed feasible and hence the donation to the community gets the go ahead.


### Proposed By

Adrien Van Hamme (Camptocamp), Gabriel Roldán

### Assigned to Release

N/A

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

Being a monolithic application, installation and configuration of GeoServer is very easy, as all its different components are bundled together, offering a simple, cohesive approach to software delivery.

People in charge of deploying and maintaining GeoServer instances usually face some very common challenges when it comes to server dimensioning, configuration, system health monitoring and corrective actions; difficulties that get incremented as systems need to ensure a certain capacity to handle request load, service availability, and overall performance.

Traditional deployments, though feasible of providing high availability, tend to require a fixed number of application instances, a single-master/multiple-slaves cluster architecture, and/or the installation and configuration of additional components to keep instances in sync.

Ensuring a given load capacity often results in over-provisioning of server resources to handle peaks on demand, which can have a negative impact on an organization’s budget, especially if deploying on a public cloud provider such as Amazon AWS, Microsoft Azure, or Google Cloud Platform.

Though a gateway/load balancer can be put in front and still make the cluster instances auto-scalable, all instances expose the whole set of functionalities GeoServer provides, despite which service(s) are under high demand, which can lead to unnecessary consumption of resources, opening attack vectors, and losing availability of unrelated capabilities when some component fails.

## Proposal

### Backwards Compatibility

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

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/Cloud-native-dockerized-geoserver-microservices-project-td5445191.html)
* [GeoTools / GeoServer PMC meeting - 2020-08-04](http://osgeo-org.1560.x6.nabble.com/PSC-meeting-notes-August-18th-2020-td5444082.html)
* [GeoTools / GeoServer PMC meeting - 2021-02-16](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-PMC-meeting-2021-02-16-td5457474.html)

