# GSIP 235 – User Profile Properties in UI & OIDC Mapping

## Overview

This proposal introduces first‑class support for **user profile properties** in GeoServer.  
The goal is to (1) map additional identity claims coming from authentication (initially OIDC) into `GeoServerUser.properties`, and (2) surface a small, fixed set of these properties in the admin UI and in the logged‑in header.

Specifically, we will:

- Map OIDC claims to `GeoServerUser.properties`.
- Show **first_name**, **last_name**, **preferred_username**, and **email** as additional columns in the **Users list**.
- Add a **Global Setting** to choose which property (or combination) GeoServer uses to display the “logged in as …” label in the UI.

**What is changing:** GeoServer already stores users' properties (see below for more details). This proposal makes a few common
profile fields—*first name, last name, preferred username, email*—first‑class. These values can appear
in the **Users** list and in the header (“Logged in as …”). In OIDC deployments, GeoServer can
(optionally) copy these values from the identity provider at login.

**Scope and defaults:** The feature is **off by default** and does not change authentication, roles, or
permissions. Storage relies on the existing `GeoServerUser.properties` bag; we simply recognize a small
set of reserved keys for display and search.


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
**Benefits for administrators**
- Quickly recognize people by name, not just by a technical username.
- Search for users by **first/last name** or **email** in addition to username.
- Present a friendlier display name in the UI without changing the real login name.

**Operational considerations**
- Backward compatible: keeping defaults means nothing changes after upgrade.
- Works with existing XML/JDBC security stores; no migration required.
- Treats the fields as PII; visibility remains limited to admins (as today).

**Non‑goals (in this GSIP)**
- No changes to how users, roles, or groups are granted or resolved.
- No REST exposure of these properties (can be discussed later).
- No in‑UI editing of these fields; the identity provider remains the source of truth.


## Proposal

### 1) Model & Reserved User Properties

`GeoServerUser` already contains a generic key–value bag:

```java
public class GeoServerUser {
    // ...
    protected Properties properties; // arbitrary KVPs persisted by the security store
    // ...
}
```

Within the scope of this GSIP, GeoServer will treat the following as **reserved internal keys** and may
apply special behavior (UI display, search, mapping from IdP claims):

- `first_name`
- `last_name`
- `preferred_username`
- `email`

**Implementation notes**
- Introduce constants to avoid typos and enable reuse across UI, filters, and services:
  ```java
  public final class UserProfileKeys {
      public static final String FIRST_NAME = "first_name";
      public static final String LAST_NAME  = "last_name";
      public static final String PREFERRED_USERNAME = "preferred_username";
      public static final String EMAIL = "email";
      private UserProfileKeys() {}
  }
  ```
- Optional helpers keep null/blank handling consistent:
  ```java
  public static Optional<String> getFirstName(GeoServerUser u) {
      return Optional.ofNullable(u.getProperties().getProperty(UserProfileKeys.FIRST_NAME))
                     .filter(StringUtils::isNotBlank);
  }
  ```
- Persistence is unchanged: both XML and JDBC user/group stores already serialize `properties`.
  Add tests to confirm round‑trip for these keys.


### 2) Authentication: map OIDC claims → `GeoServerUser.properties`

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

**Configuration (OIDC filter): writable services & UI gating**

- Add a checkbox: **“Update user profile properties from OIDC claims.”**
- **Enable the checkbox only when the selected GeoServer Role Service is writable.**
  The filter will still **re‑check at runtime** and update properties **only if** the
  effective backing store is writable.
- This keeps behavior safe in mixed setups and avoids write attempts on read‑only stores.

**Runtime flow (sketch)**

```java
if (settings.isUpdateUserPropsFromOidc()) {
    UserGroupService ug = securityMgr.getActiveUserGroupService(); // effective store
    if (ug != null && ug.isWritable()) { // guard writes
        GeoServerUser u = ug.getUserByUsername(username);
        if (u != null) {
            Properties p = u.getProperties();
            UserProfileMapper.applyOidcClaims(p, claims);
            ug.updateUser(u); // persist
        }
    }
}
```

**Shared mapping utility**

```java
public final class UserProfileMapper {
    public static void applyOidcClaims(Properties p, Map<String, Object> claims) {
        setIfPresent(p, UserProfileKeys.FIRST_NAME,         getStr(claims, "given_name"));
        setIfPresent(p, UserProfileKeys.LAST_NAME,          getStr(claims, "family_name"));
        setIfPresent(p, UserProfileKeys.PREFERRED_USERNAME, getStr(claims, "preferred_username"));
        setIfPresent(p, UserProfileKeys.EMAIL,              getStr(claims, "email"));
    }
    private static void setIfPresent(Properties p, String key, String val) {
        if (val != null && !val.trim().isEmpty()) p.setProperty(key, val.trim());
    }
    private static String getStr(Map<String,Object> m, String k) {
        Object v = m.get(k);
        return v == null ? null : String.valueOf(v);
    }
}
```



### 3) Admin UI: show fixed profile columns in **Users list**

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

**Global toggle**  
A **WebUI** global option controls whether these profile columns are shown. When enabled,
and when the active UserGroupService provides the values from storage, the four columns
are rendered; otherwise the cells are blank.

**Search & performance**  
- Extend the search box to match these fields (simple “contains”).  
- For JDBC stores, prefer server‑side filtering; for XML stores, in‑memory filtering is
  acceptable for small installations.


### 4) Global Setting: choose how the UI shows the logged‑in name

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

**Additional WebUI option**  
Add a checkbox: **“Show profile columns in Users list”** (default: off). When enabled,
the Users list renders the four extra columns described above.

The “Logged in as …” header continues to use the configured strategy with
fallback to **username** when the selected values are missing.


**Email privacy controls in Users list**

**Email display mode (applies when Email column is shown):**
1. **Hidden** – do not render the Email column.  
2. **Domain only (recommended default)** – show only the email domain (e.g., `example.com`).  
3. **Masked** – mask the local part (e.g., `p***@example.com`).  
4. **Full** – show the full email address.

**Reveal behavior (for Domain only / Masked):**
- **On click or keyboard focus**, replace the cell contents via AJAX with the **full email** for that row.  
- Optional **hover/focus tooltip** can be enabled, but click/focus is preferred for accessibility and reduced shoulder‑surfing.  
- Do **not** preload the full email in the DOM and hide via CSS; fetch it on demand to minimize casual scraping.

**Search behavior:**
- Searching by email matches the **full** address, even if the table shows only domain/masked.

**Email display mode control**  
Add a **WebUI** selector for **Email display mode** with options: *Hidden*, *Domain only (default)*, *Masked*, *Full*.
This setting governs how the Email column is rendered in the Users list **when the “Show profile columns in Users list” option is enabled**.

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

**Additional checks**  
- OIDC property updates happen only when (a) the checkbox is enabled, (b) the selected Role Service is writable (UI gating),
  and (c) the active User/Group store is writable (runtime gating).  
- Users list toggle hides/shows the four columns correctly.

- **Email display mode**: verify Hidden/Domain only/Masked/Full behaviors; ensure reveal-on-click/focus fetches the full
  address on demand (not present in the DOM before reveal) and works with keyboard navigation; tooltip (if enabled) appears
  on hover/focus.

- **Search vs display**: confirm that search matches the **full** email even when the table shows only domain/masked.


## Documentation

- **User Manual → Security → Authentication with OIDC**: include a claim‑to‑property mapping table.  
- **Admin UI → Global Settings → WebUI Settings**: describe the **Logged‑in display name** option and fallbacks.  
- **Security → Managing Users**: note the four read‑only columns and their origin.  


## Alternatives Considered

- **Free‑form display template** (e.g., `${first_name} ${last_name}`): more flexible but higher support and i18n complexity. Could be added later.  
- **Editable fields in GeoServer**: rejected for now; the IdP should be the source of truth.

## Future Extensions

- **Other filters** (e.g., BASIC+LDAP, SAML) could adopt the same mapper. While duplicating profile sync
  in each filter is not ideal, a shared `UserProfileMapper` minimizes drift.
- **Preferred pattern:** rely on what `UserGroupService` reads from the store; filters should update
  only when the store is writable. GeoServer will continue to look up the reserved keys in
  `GeoServerUser.properties` regardless.
- **Configurable mapping:** a follow‑up GSIP could allow custom claim→property mappings.
- **REST/audit exposure:** out of scope here; if introduced later, treat fields as PII and keep disabled by default.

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

### Global Settings → WebUI Settings showing “Email display mode” option using the selected strategy.  

<img width="512" height="512" alt="image" src="https://github.com/user-attachments/assets/d9fc8b41-a5e8-4a23-8d28-51f681dd676d" />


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
