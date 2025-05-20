GeoServer 3 project is underway, updating key technologies and components over the course of 2025.

## About GeoServer 3

* [GeoServer 3 Crowdfunding](https://geoserver.org/sponsor/gs3-crowdfunding) (Includes FAQ)
  * [Project Plan](https://docs.google.com/document/d/1EmI1kDsqeoxB9GANiiaZy56RY0pWbl6GqD4fq8EJ4oo/edit?tab=t.0#heading=h.u9va0zovek8y)
  * [[GSIP-226]]
* [2024 roadmap plans](https://geoserver.org/behind%20the%20scenes/2024/01/03/roadmap.html)
  * [GeoServer 2024 Q3 Developer Update](https://geoserver.org/behind%20the%20scenes/2024/07/22/developer-update.html)
  * [GeoServer 2024 Q4 Developer Update](https://geoserver.org/behind%20the%20scenes/2024/10/04/developer-update.html)
* [GeoServer 2025 Roadmap](https://geoserver.org/behind%20the%20scenes/2025/01/13/roadmap.html)
  * [GeoServer 2025 Q2 Developer Update](https://geoserver.org/behind%20the%20scenes/2025/05/13/developer-update.html)

### Technology Update

The following updates are required for spring-framework-6, each update requiring several others to occur at the same time.

![gs3-updates](https://github.com/user-attachments/assets/b50b53ce-2660-4caf-bedb-ca2240662ec6)

# Milestone 1 Preparation (May-July)

This activity is targeted for the bulk of the work, doing everything possible ahead of time before the migration to spring-framework-6. Major updates to Wicket user interface library, replacing the image processing engine, and updating to Java 17 can all be performed ahead of time.

Development activities:

* ImageN Online Code Sprint (May 26-30)
* Milestone 1 deliverables to be included in GeoServer 2.28.0 release in September (following GeoServer time boxed release cycle).

<img width="839" alt="image" src="https://github.com/user-attachments/assets/53fe307c-de57-4eae-a4e5-83a9e5825e03" />

Progress:

* [ ] [[Upgrade to Java 17]]
* [ ] [[Migrate to ImageN 1.0]]

# Milestone 2 Migration (Aug - Oct)

The migration to spring-framework-6 is a carefully coordinated activity across nine codebases. This places a “code-freeze” on development while updates are performed.

Development activities:

* [[GeoServer 3 Sprint]] - in person code sprint in September/October after the release of GeoServer 2.28.0.
* Milestone 2 deliverables compile and function well enough to be run locally in a development environment 

<img width="840" alt="image" src="https://github.com/user-attachments/assets/1f26dab6-5445-4232-a5d9-14fa8f446f29" />

Progress:

* [ ] [[Migrate to spring-framework-6]]
* [ ] [[Migrate to spring-security 6]]
* [ ] [[Remove spring-security-oauth plugin]]
* [ ] [[Remove spring-security-keycloak plugin]]
* [ ] [[Migrate to Jakarta Enterprise Edition]] / [[Jakarta-EE]]
* [ ] [[Upgrade to Apache Wicket 10]]


# Milestone 3 Delivery (Nov - Dec)

With the core projects updated and the end of the “code-freeze” integration testing with downstream applications and community modules can be performed.

Development activities:

* Milestone 3 deliverables available via nightly builds by end of the year for testing
* GeoServer 3.0 would be slated for wider use in March (following GeoServer's time-boxed schedule).

<img width="851" alt="image" src="https://github.com/user-attachments/assets/b3d26c72-1f89-4358-95e7-2cb060ab0320" />

Progress:

* [ ] Upgrade to Tomcat 10
* [ ] Community Modules
* [ ] Integration Testing
* [ ] UX Refactor and GeoServer 3 Theme


