# GSIP 235 – User Profile Properties in UI & OIDC Mapping
**Disclosure:** _This document includes text edited with OpenAI’s ChatGPT and AI-generated images used solely for demonstration. The project maintainers are responsible for validating accuracy and fitness for purpose. The mock-ups are non-binding and may not reflect the final UI. © Respective authors. “ChatGPT” is a trademark of OpenAI._
## Overview

This proposal introduces first‑class support for **user profile properties** in GeoServer.  
The goal is to (1) map additional identity claims coming from authentication (initially OIDC) into `GeoServerUser.properties`, and (2) surface a small, fixed set of these properties in the admin UI and in the logged‑in header.

Specifically, we will:

- Map OIDC claims to `GeoServerUser.properties`.
- Show **first_name**, **last_name**, **preferred_username**, and **email** as additional columns in the **Users list**.
- Add a **Global Setting** to choose which property (or combination) GeoServer uses to display the “logged in as …” label in the UI.

This GSIP is intentionally minimal in scope and backwards compatible.

### Proposed By

Alessio Fabiani

### Assigned to Release

TBD (targeting 2.28+)

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

## Motivation

GeoServer currently displays only the `username` in the admin header and the security pages. Modern identity providers (IdPs)—in particular OIDC providers—supply richer profile data such as **given name**, **family name**, **preferred username**, and **email**. Persisting and presenting a small subset of these fields improves:

- **Usability:** administrators immediately recognize people by name.  
- **Consistency:** the UI can show a friendly display name without changing the actual login name.  
- **Integration:** audits and external tools can rely on stable profile fields.  


## Proposal

### 1) Authentication: map OIDC claims → `GeoServerUser.properties`

**Scope:** OIDC authentication filters only (no change to BASIC/LDAP in this GSIP).

**Behavior**

On successful OIDC login, the following standard claims (when present) are copied into `GeoServerUser.properties` with these keys:

| OIDC claim       | Stored as property |
|------------------|--------------------|
| `given_name`     | `first_name`       |
| `family_name`    | `last_name`        |
| `preferred_username` | `preferred_username` |
| `email`          | `email`            |

- No change to the canonical `username` or to role/group resolution.  
- Properties are updated on each successful login (idempotent). Missing claims leave the existing property value unchanged.  
- Non‑OIDC logins are unaffected.  

**Implementation Notes**

- Extend the OIDC auth filter(s) to extract claims *after* token verification and *before* persisting/updating the `GeoServerUser`.  
- Both XML and JDBC security stores already support arbitrary user properties; verify serialization and add tests as needed.  
- Provide a tiny mapping utility with safe normalization (trim, null/blank checks).  
- Future‑proofing: the mapping can be made configurable in a follow‑up GSIP.


### 2) Admin UI: show fixed profile columns in **Users list**

**Scope:** `UserGroupService` pages, specifically the **Users list**.

**Behavior**

- Add four read‑only columns: **First name**, **Last name**, **Preferred username**, **Email**.  
- Values are read from `GeoServerUser.properties`. If missing, show blank.  
- The search box also matches these fields (simple “contains”).  
- No changes to user create/edit forms in this GSIP (editing stays out of scope; the IdP is the source of truth).

**Implementation Notes**

- Extend the Wicket table model to fetch the new properties.  
- Keep column widths modest and layout consistent with current theme.  
- Optionally add a tooltip clarifying that values come from the IdP when OIDC is enabled.


### 3) Global Setting: choose how the UI shows the logged‑in name

**Scope:** Global Settings → *WebUI Settings* and `GeoServerBasePage` header.

**Behavior**

Add a **Logged‑in display name** setting controlling the “Logged in as …” label in the header. Options:

1. **Username** (default – preserves current behavior)  
2. **Preferred username**  
3. **First name + Last name**  
4. **First name + Last name (fallback to preferred username, then username)**

When the selected values are absent, fallback proceeds to **username**.

**Implementation Notes**

- Add an enum configuration (e.g., `DisplayNameStrategy`) stored in global settings.  
- Compute the display name in a small resolver used by the header. Example:

```java
public final class DisplayNameResolver {

  public static String resolve(Authentication auth, DisplayNameStrategy strategy) {
    String username = GeoServerSession.get().getUsername();
    GeoServerUser user = GeoServerUserUtils.lookup(username); // obtain the full user with properties
    Map<String, String> p = user.getProperties();

    switch (strategy) {
      case PREFERRED_USERNAME:
        return firstNonBlank(p.get("preferred_username"), username);
      case FIRST_LAST:
        return joinNames(p.get("first_name"), p.get("last_name"), username);
      case FIRST_LAST_WITH_FALLBACK:
        String fl = joinNamesOrNull(p.get("first_name"), p.get("last_name"));
        if (isNotBlank(fl)) return fl;
        if (isNotBlank(p.get("preferred_username"))) return p.get("preferred_username");
        return username;
      case USERNAME:
      default:
        return username;
    }
  }
}
```

Header wiring (excerpt):

```java
WebMarkupContainer loggedInAsForm = new WebMarkupContainer("loggedinasform");
String display = DisplayNameResolver.resolve(
    GeoServerSession.get().getAuthentication(), globalSettings.getDisplayNameStrategy());
loggedInAsForm.add(new Label("loggedInUsername", display));
loggedInAsForm.setVisible(!anonymous);
add(loggedInAsForm);
```


## Backwards Compatibility

- Default remains **Username** only; existing installations are unchanged after upgrade.  
- Non‑OIDC environments will simply see empty values in the extra Users list columns.  
- No change to security semantics (authentication/authorization unaffected).


## Security & Privacy

- The four fields may constitute **PII**.  
  - Document clearly what is stored and where (XML/JDBC security stores).  
  - Avoid logging property values at INFO or higher.  
  - Respect current page permissions: only administrators (or equivalent) can view the Users list.  
- This GSIP does not expose these properties via REST; that can be considered separately.


## Configuration & Persistence

- Reuse existing `GeoServerUser` property persistence in XML/JDBC stores.  
- Global setting persisted with other global configuration and included in backups.  
- No migration required.


## Internationalization

- Add i18n keys for new column headers and Global Settings labels/tooltips.  
- Keep option text concise and consistent with existing UI language.


## Testing

- **Unit tests**
  - OIDC claim mapping (each field present/absent; idempotent updates).  
  - DisplayNameResolver strategies and fallback logic.  

- **Wicket/UI tests**
  - Users list renders new columns; blanks when properties are missing.  
  - Search matches on the new fields.  
  - Header shows the correct display name for each strategy.  

- **Integration tests**
  - End‑to‑end OIDC login populates properties; subsequent page load shows the chosen display name.  


## Documentation

- **User Manual → Security → Authentication with OIDC**: include a claim‑to‑property mapping table.  
- **Admin UI → Global Settings → WebUI Settings**: describe the **Logged‑in display name** option and fallbacks.  
- **Security → Managing Users**: note the four read‑only columns and their origin.  


## Alternatives Considered

- **Free‑form display template** (e.g., `${first_name} ${last_name}`): more flexible but higher support and i18n complexity. Could be added later.  
- **Editable fields in GeoServer**: rejected for now; the IdP should be the source of truth.  


## Acceptance Criteria

1. After OIDC login, `GeoServerUser.properties` contains the mapped claims when present.  
2. Users list shows **First name**, **Last name**, **Preferred username**, **Email**; search includes those fields.  
3. Global setting changes the header display name according to the selected strategy with correct fallbacks.  
4. Default configuration preserves current behavior (username only).  
5. Tests and docs updated.  


## Mockups (non‑normative)

### Users list with additional columns.

<img width="768" height="512" alt="UserGroupList-mockup" src="https://github.com/user-attachments/assets/c8176c74-4645-4146-99d6-1b9af9f77ad9" />

### Global Settings → WebUI Settings showing “Logged‑in display name” option and header using the selected strategy.  

<img width="512" height="512" alt="GelobalSettings-WebUI-mockup" src="https://github.com/user-attachments/assets/120c649d-9859-414a-b5b4-3feb9a6275d4" />

## Feedback

TBD


## Voting (PSC)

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

- Discussion thread: TBD  