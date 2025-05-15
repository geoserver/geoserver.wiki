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

### Technoogy Update

The following updates are required for spring-framework-6, each update requiring several others to occur at the same time.

![gs3-updates](https://github.com/user-attachments/assets/b50b53ce-2660-4caf-bedb-ca2240662ec6)

# Milestone 1 Preparation (May-July)

This activity is targeted for the bulk of the work, doing everything possible ahead of time before the migration to spring-framework-6. Major updates to Wicket user interface library, replacing the image processing engine, and updating to Java 17 can all be performed ahead of time.

Development activities:

* ImageN Online Code Sprint (May 26-30)
* Milestone 1 deliverables to be included in GeoServer 2.28.0 release in September (following GeoServer time boxed release cycle).

Progress:

* [ ] [[Upgrade to Java 17]]
* [ ] [[Migrate to ImageN 1.0]]

# Milestone 2 Migration (Aug - Oct)

The migration to spring-framework-6 is a carefully coordinated activity across nine codebases. This places a “code-freeze” on development while updates are performed.

Development activities:

* [[GeoServer 3 Sprint]] - in person code sprint in September/October after the release of GeoServer 2.28.0.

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

* Milestone 3 activities available early-access by end of the year, and slated for wider use in March (following GeoServer's time-boxed schedule).

Progress:

* [ ] Upgrade to Tomcat 10
* [ ] Community Modules
* [ ] Integration Testing
* [ ] UX Refactor and GeoServer 3 Theme


