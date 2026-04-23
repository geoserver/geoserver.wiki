# GSIP 239 ‐ Promote OIDC Community Module to Extension

## Overview

### Proposed By

Alessio Fabiani (afabiani)

### Assigned to Release

This proposal was initially for GeoServer 3.0.0, it has been updated to allow for public testing and will resume for 3.0.1 release.

### State

* [x] Under Discussion
* [x] In Progress (released as pending for community feedback, resume for 3.0.1 release)
* [ ] Completed 
* [ ] Rejected
* [ ] Deferred

### Motivation

The OpenID Connect (OIDC) community module provides OAuth2/OpenID Connect authentication integration for GeoServer. It has been widely adopted by the GeoServer community and is used in production environments across many organizations for Single Sign-On (SSO) with identity providers such as Google, GitHub, Microsoft Azure/Entra, Keycloak, and other OIDC-compliant providers.

The module has recently undergone a complete rewrite to leverage Spring Security 6+ public APIs, replacing the deprecated `spring-security-oauth` library. This modernization ensures future-proof compatibility with the Spring ecosystem and aligns with GeoServer 3.0's migration to Spring 7 and Jakarta EE.

Given its maturity, wide adoption, active maintenance, comprehensive documentation, and strong test coverage, the OIDC module is ready to graduate from community to extension status.

## Proposal

Promote the `sec-oauth2-openid-connect` community module (located at `src/community/security/oidc/`) to an official GeoServer extension. The module consists of three sub-modules:

- **oidc-core** (`gs-sec-oidc-core`): Core OIDC authentication logic, including OAuth2 login flow, resource server (bearer token) support, JWT handling, role resolution, and Spring Security integration.
- **oidc-web** (`gs-sec-oidc-web`): Wicket-based administration UI panels for configuring OIDC authentication filters, including discovery client, provider-specific settings, and role configuration.
- **oidc-assembly** (`gs-sec-oidc-assembly`): Assembly module for packaging the extension.

### Key Features

- **OAuth2 Login (Authorization Code Flow)**: Full SSO login support with configurable OIDC providers.
- **Resource Server (Bearer Token)**: API access via JWT and opaque bearer tokens.
- **Multiple Provider Support**: Pre-configured support for Google, GitHub, Microsoft Azure/Entra, Keycloak, and generic OIDC providers.
- **Flexible Role Resolution**: Roles can be extracted from ID tokens, access tokens, the UserInfo endpoint, or Microsoft Graph API.
- **Opaque Token Support**: Token introspection for non-JWT tokens.
- **OIDC Discovery**: Automatic configuration via `.well-known/openid-configuration` endpoints.
- **Configurable JWS Algorithms**: Support for both asymmetric (RS256, etc.) and symmetric (HMAC) signature verification.
- **Admin UI Integration**: Full Wicket-based configuration panels integrated into the GeoServer admin console.

### Checklist: Requirements for Extension Promotion

The following requirements from the [community module promotion policy](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html) are addressed:

#### 1. The module is not site-specific

The OIDC module is fully configurable through the GeoServer admin UI and supports any standards-compliant OpenID Connect provider. It contains no hard-coded domain names or site-specific configurations. It is of broad interest to the GeoServer community, as OIDC/OAuth2 is the de facto standard for modern identity federation and SSO.

#### 2. The module has a designated and active maintainer

**Maintainer:** Alessio Fabiani (afabiani) - GeoServer PSC member.

The module is actively maintained with continuous improvements. Recent work includes:

- Complete rewrite to Spring Security 6+ public APIs (January 2025)
- Spring 7 / Jakarta EE compatibility (February 2026, GEOS-12039)
- UI refactoring and improvements (GEOS-11994)
- Opaque token support addition
- Resource server mode implementation
- Keycloak integration tests with Testcontainers
- Ongoing bug fixes and enhancements

#### 3. The module is considered stable

The OIDC module has been part of GeoServer since GeoServer 2.15 and has been in production use for several years across many organizations. The recent rewrite (January 2025) modernized the implementation while preserving the well-established feature set. The module has been tested with multiple identity providers (Google, GitHub, Azure/Entra, Keycloak) and has demonstrated reliable operation in production environments.

Key stability indicators:
- Multi-year production usage history
- Successful migration through major framework upgrades (Spring Security 5 -> 6 -> 7, javax -> Jakarta)
- Active community of users reporting issues and contributing improvements
- Integration tests using Keycloak Testcontainers for automated end-to-end validation

#### 4. The module passes all tests and QA checks

All tests pass successfully. The module was verified on February 18, 2026:

```
Tests run: 43, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

**Test breakdown:**
- `oidc-core`: 27 test files covering all core packages (common, login, resource server, spring integration)
- `oidc-web`: 11 test files including Wicket UI tests and Keycloak integration tests (using Testcontainers)
- Total: **38 test files** covering **40 source files**

#### 5. The module maintains 60% test coverage

The module **significantly exceeds** the 60% minimum coverage requirement. JaCoCo coverage analysis (run on February 18, 2026, with profile `-Pjacoco`) reports:

| Module | Instruction Coverage | Branch Coverage | Classes Analyzed |
|--------|---------------------|-----------------|-----------------|
| **oidc-core** | **85%** (5,679 of 6,654) | **74%** (506 of 675) | 38 |
| **oidc-web** | **81%** (1,660 of 2,049) | **76%** (26 of 34) | 15 |

**Package-level breakdown (oidc-core):**

| Package | Instruction Coverage | Branch Coverage |
|---------|---------------------|-----------------|
| `resourceserver` | 91% | 66% |
| `spring` | 89% | 74% |
| `login` | 88% | 76% |
| `common` | 74% | 71% |

**Package-level breakdown (oidc-web):**

| Package | Instruction Coverage | Branch Coverage |
|---------|---------------------|-----------------|
| `resourceserver` | 100% | n/a |
| `login` | 80% | 76% |

Both modules are well above the 60% threshold, with an overall instruction coverage of approximately **84%**.

#### 6. The module has no IP violations

The module uses only open-source dependencies with licenses compatible with GeoServer's GPL license:
- Spring Security OAuth2 (Apache 2.0)
- Nimbus JOSE+JWT (Apache 2.0)
- Apache HttpClient 5 (Apache 2.0)
- Jackson (Apache 2.0)

No proprietary or GPL-incompatible code is included.

#### 7. The module has a page in the user manual

The OIDC module has **extensive documentation** in the GeoServer user manual at `doc/en/user/source/community/oidc/`:

| Document | Description |
|----------|-------------|
| `index.rst` | Module overview and table of contents |
| `installing.rst` | Installation instructions (download, Docker, build from source) |
| `configuring.rst` | Basic configuration guide (login settings, redirect URIs, logout, bearer JWT) |
| `role-config.rst` | Role source configuration (ID token, access token, UserInfo, MS Graph) |
| `advanced.rst` | Advanced topics (troubleshooting, logging, resource server) |
| `oauth2/google.rst` | Google OAuth2 provider setup guide |
| `oauth2/github.rst` | GitHub OAuth2 provider setup guide |
| `oauth2/azure.rst` | Microsoft Azure/Entra setup guide |
| `oauth2/keycloak.rst` | Keycloak setup guide with Docker instructions |
| `oauth2/generic.rst` | Generic OIDC provider setup guide |

The documentation includes **130+ screenshots and images** illustrating configuration steps for each provider.

#### 8. The maintainer has signed the GeoServer Contributor Agreement

Alessio Fabiani is a GeoServer PSC member and has signed the OSGeo Contributor Agreement. Copyright assignment to OSGeo is in order.

### Backwards Compatibility

This module is a **complete replacement** for the previous `sec-oauth2-openid-connect` community module, which was built on the now-deprecated `spring-security-oauth` library. While the configuration parameters are mostly the same, **the old extension must be completely removed and the new one installed and reconfigured from scratch**. Existing OIDC filter configurations are not automatically migrated.

Key differences from the previous implementation:

- **New extension JARs**: The old `gs-sec-oauth2-openid-connect` artifacts must be replaced with the new `gs-sec-oidc-core` and `gs-sec-oidc-web` JARs. The two sets of JARs are not compatible and must not coexist in `WEB-INF/lib`.
- **Reconfiguration required**: OIDC authentication filters must be recreated through the admin UI. While the overall configuration concepts (client ID, client secret, scopes, endpoints, role sources) remain familiar, the filter must be set up anew.
- **Filter chain update**: A new `oauth-callback` filter chain with ant patterns `/oauth2/authorization/**,/login/oauth2/code/**` must be configured and placed before `webLogin`.
- **Stricter token validation**: Invalid token signatures are now always rejected. Previously they could be accepted if "enforce token validation" was set to `false`. The "enforce token validation" flag now only tolerates invalid claims, which is a reasonable security improvement.
- **Spring Security 6+ native APIs**: The implementation leverages Spring's public OAuth2 Client and Resource Server APIs instead of the deprecated `spring-security-oauth` library, ensuring long-term maintainability and compatibility with Spring 7.

## Feedback

*(Community feedback will be collected here during the discussion period.)*

* Forum: https://discourse.osgeo.org/t/gsip-239-promote-oidc-community-module-to-extension/152404

* Q: Does it have sufficient real-world experience to be an extension?

  This module has been available for use in 2.28.x series, so there may very well be production use to report.
  There is also the option of marking the plugin as "pending", which publishes the plugin alongside GeoServer 3.
  
  A: The module has been marked as "pending" and is available for download in 3.0-RC. When it has more real-world experience this can be resumed for 3.0.1 release.
  

## Voting

Project Steering Committee:

* Alessio Fabiani: 👍 (author of this proposal)
* Andrea Aime: +1
* Ian Turton: +1
* Jody Garnett: -0
* Jukka Rahkonen: +1
* Kevin Smith:
* Simone Giannecchini:
* Torben Barsballe: +1
* Nuno Oliveira: +1
* Peter Smythe: +1

## Links

* [OIDC Module Source Code](https://github.com/geoserver/geoserver/tree/main/src/community/security/oidc)
* [OIDC User Documentation](https://docs.geoserver.org/latest/en/user/community/oidc/index.html)
* [Community Module Promotion Policy](https://docs.geoserver.org/latest/en/developer/policies/community-modules.html)
* [GEOS-11272 - spring-security-oauth replacement](https://osgeo-org.atlassian.net/browse/GEOS-11272)
* [GEOS-12039 - Spring 7 Upgrade](https://osgeo-org.atlassian.net/browse/GEOS-12039)
* [GEOS-11994 - OIDC UI Improvements](https://osgeo-org.atlassian.net/browse/GEOS-11994)
