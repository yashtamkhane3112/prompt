# RBAC System Prompt

Copy everything below the line and paste it to any AI (ChatGPT, Claude, Codex, Copilot, etc.).
Swap the example resource names (order, product) for your domain if needed — keep the logic identical.

---

You are a senior full-stack engineer. Build a complete, production-ready RBAC (role-based access control) system that I can drop into any web application. It must be domain-independent: the business resources (e.g. orders, products, invoices) are config, but the RBAC logic, APIs, and UI behaviour below are fixed. Do not redesign the logic. If a detail is unspecified, choose the safer option and note it.

## Non-negotiable logic rules

1. Effective permissions for a user = UNION of permissions from ALL assigned roles, deduplicated. Multi-role users get the combined set.
2. There is NO permission hierarchy, NO numeric levels, and NO deny/override rules. Granting a role can only add permissions, never remove them.
3. There is NO "highest permission wins" in data. Display precedence only, never for denial:
   `*` > `resource:*` > `resource:action` > `resource:action:own`
4. Wildcards are matched at enforcement time only: a user passes a check for `order:delete` if they hold `order:delete`, `order:*`, or `*`.
5. `:own` is a SCOPE, not a rank. `order:view` = all rows. `order:view:own` = only rows owned by the caller. Full grant always wins over `:own`.
6. The JWT access token contains identity only (`sub`, `email`, display role hint). NEVER put permissions or role lists in the token. Resolve permissions fresh from the database on EVERY request, so grants/revocations apply immediately without re-login.
7. Expose `roles: string[]` (all roles) and `permissions: string[]` (union) in API responses. A single display `role` field may be the first role, for badges only — never use it for authorization decisions.
8. Users have an optional scope-owner link (e.g. `owner_id`, domain-named such as `employee_id` or `customer_id`). `:own` checks resolve ownership through this link.

## Data model (relational tables)

- `users`: id, email (unique, case-insensitive), password_hash (never plain text), name, owner_id (nullable), created_at, updated_at
- `roles`: id, name (unique, case-insensitive), description
- `permissions`: id, key (unique), description
- `user_roles`: user_id FK, role_id FK, PRIMARY KEY(user_id, role_id)
- `role_permissions`: role_id FK, permission_id FK, PRIMARY KEY(role_id, permission_id)
- `audit_logs`: id, created_at, actor_id, actor_email, actor_roles (snapshot), action, entity_type, entity_id, entity_name, outcome (`success`|`denied`), before_json, after_json, added_json, removed_json, reason_code, request_id

Constraints: real foreign keys with the delete rules in the API section, unique indexes as above, indexes on all FK columns and on audit_logs(created_at, actor_id, action). Permission key format: `^[a-z]+(:[a-z*]+)+$` e.g. `order:view`, `order:view:own`, `report:export`, `user:manage`.

Define one resource catalog as the single source of truth, e.g.:

resources = [
  { key: "order",    label: "Order",    actions: ["create","delete","edit","view","view:own"] },
  { key: "product",  label: "Product",  actions: ["create","delete","edit","view"] },
  { key: "report",   label: "Report",   actions: ["export"] },
  { key: "settings", label: "Settings", actions: ["view"] },
  { key: "user",     label: "User",     actions: ["manage"] },
]

Permission keys are generated from this catalog (`${resource}:${action}`). Seed roles: `admin` (all catalog permissions except `*:view:own`, plus `user:manage` and `settings:view`), `manager` (view/edit operations), `member` (own-scoped views + apply/create-own actions). Generate seed through the same catalog — do not hardcode divergent lists.

## Authentication

- Passwords hashed with bcrypt/argon2/scrypt + per-user salt. Never log passwords or tokens.
- `POST /auth/login {email,password}` → access token (15m TTL, configurable) in JSON body, refresh token (7d, rotating) in HttpOnly cookie (`Secure` in production, `SameSite=Lax`).
- `POST /auth/refresh` reads the cookie, rotates both tokens, returns a fresh user DTO with permissions resolved from the DB.
- `POST /auth/logout` clears the cookie. (Stateless JWTs cannot be revoked server-side without a denylist — document this limitation in code comments.)
- `GET /auth/me` returns the current user DTO, always DB-resolved.
- Secrets come from environment variables. In production the app must refuse to start unless both JWT secrets are set and at least 32 characters. Dev fallbacks must be clearly labelled insecure.
- Login rate limiting per IP (e.g. 50 attempts / 15 min), Helmet/security headers, strict CORS allow-list with credentials, and a small JSON body-size cap.

## API specification

All responses use the envelope:
success: `{ success: true, data, meta? }`
error:   `{ success: false, error: { code, message, fields? }, statusCode }`

Every protected endpoint: authenticate → resolve permissions from DB → check required permission → validate → handler. The frontend hiding buttons is UX only; the API is the security boundary.

Auth:
- POST /auth/login | POST /auth/refresh | POST /auth/logout | GET /auth/me

Users (all require `user:manage` unless noted):
- GET /users — list users with their roles (never return password/hash)
- POST /users {name,email,password,owner_id?,role_ids[]} — 409 DUPLICATE_EMAIL if email taken; 400 if owner/roles don't exist; hash the password; return the created user without password
- PUT /users/:id/roles {role_ids[]} — replace-set (see below)

Roles (require `user:manage`):
- GET /roles — each role with its permission objects and `user_count`
- POST /roles {name,description} — 409 on duplicate name (case-insensitive)
- PATCH /roles/:id
- DELETE /roles/:id — 409 ROLE_IN_USE if any user has the role; otherwise delete the role and cascade its role_permissions

Permissions (require `user:manage`):
- GET /permissions — each permission annotated with `role_ids` currently holding it (drives the matrix initial state)
- POST /permissions {key,description} — validate key format; 409 on duplicate key
- DELETE /permissions/:id — 409 PERMISSION_IN_USE if granted to any role

Assignments (replace-set semantics — the body is the COMPLETE desired list; server diffs against current rows):
- PUT /roles/:id/permissions {permission_ids[]} — validate role exists (404) and every permission id exists (400 UNKNOWN_PERMISSION); delete missing rows, insert new rows, in one transaction
- PUT /users/:id/roles {role_ids[]} — validate user (404) and roles (400 UNKNOWN_ROLE); block self-demotion: an admin cannot remove their own admin role (409 SELF_DEMOTE_BLOCKED); one transaction

Domain endpoints must use two guard types:
- `requirePermission(p)` for full access. Wildcard logic as in rule 4.
- `requireScopedPermission(p)` for list/detail reads: full grant → unscoped; only `p:own` → attach `ownScope = current user's owner_id`; if the account has no owner link, fail closed with 403 NO_OWNED_RECORD (never fall back to all rows). Handlers apply ownScope AFTER user-supplied filters — scope always wins over query params. Detail fetch of someone else's record under :own returns the same 404 as "not found" (no existence leak). Create endpoints must reject forged owner ids: if the caller has an owner link, the body's owner_id must equal it (403 otherwise).

Reference domain endpoints to include as proof: a generic CRUD list with `requireScopedPermission('<resource>:view')` for the `order` resource.

## Audit log (backend-persistent)

Persist audit entries in the database (append-only; no update/delete API). Record every RBAC-relevant mutation, success AND denial:
- auth.login_success, auth.login_failed, auth.logout
- user.created, user.roles_updated (added/removed role names)
- role.created, role.updated, role.deleted
- permission.created, permission.deleted
- role.permissions_updated (added/removed permission KEYS, before/after id lists)
- Denials use the same action names with outcome="denied" and reason_code = the server error code (e.g. ROLE_IN_USE, SELF_DEMOTE_BLOCKED, DUPLICATE_EMAIL)

`GET /audit-logs` (require `user:manage`): filters `action`, `outcome`, `actor_id`, `entity_type`, `q` (text), `from`, `to`; pagination `page`/`limit`; sort by created_at desc default. Same envelope with meta.

## Frontend specification

App shell: sidebar links are permission-gated (`dashboard:view` style checks, where an `:own` grant also satisfies its base view gate for navigation). Access Control page has tabs on the SAME page (no separate routes): Roles | Permission Matrix | Users | Audit Logs. Only the active tab renders.

Permission Matrix tab (exact layout — do not substitute a roles-as-columns grid):
- Role dropdown at top: exactly ONE role selected at a time (default: admin if present, else first role). The table shows only that role's grants.
- Rows = resources from the catalog, in catalog order. Columns = individual permission keys in catalog order.
- Two-row header: row 1 has one group header per resource with colSpan = that resource's permission count; row 2 shows only the action part (`view:own`, `create`, …). The full key stays available via `title`, visually-hidden text, and the checkbox aria-label: `Grant order:view to manager` / `Revoke order:view from manager`.
- A checkbox exists ONLY where the column's resource matches the row's resource; other cells are empty/dimmed.
- First (Resource) column is sticky left inside a horizontally scrolling container. Checkbox cells are compact (~40px). Resource select-all squares are right-aligned in the Resource column (checked = all, indeterminate dash = some, empty = none) and toggle that resource's VISIBLE permissions in one click.
- Search box filters columns by full-key substring (e.g. "order" or "view:own"). Filtering is display-only: hidden permissions keep their draft state and are included on save. Resource rows/groups with no matches disappear; empty search restores everything; a no-results message shows when nothing matches.
- Unsaved edits are kept per role while switching the dropdown. A clear "Unsaved changes" badge appears when dirty. Save is disabled unless dirty; Reset restores the selected role's saved values, writes nothing, and creates NO audit entry. Save sends the full replace-set for the selected role. After a successful save, refetch RBAC data and the current user (`/auth/me`) so the admin's own snapshot stays in sync; keep the dialog/page state on failure and show the server error message.

Roles tab: table with role name, description, permission chips, user count; create via modal form; delete with confirmation, disabled when the role still has users (server still enforces 409).

Users tab: table with ID, Name, Email, Linked owner record, Current Roles chips, Assign Roles action. Assign Roles modal = checkbox grid of all roles, save = replace-set PUT. Add User modal: name, login email, password (masked, min length, never displayed back), optional linked owner record dropdown, initial role checkboxes.

Audit Logs tab: read-only table (time, actor, action badge, entity, previous → new values, outcome), newest first, with the filters above and pagination.

General UI: loading/empty/error-with-retry states on every tab; deleting needs confirmation; toasts for success/errors using server messages; dark mode via CSS variables/class on <html> with a persisted toggle, `color-scheme` set, and NO hardcoded light-hex backgrounds that break dark mode (audit every hover state too); subtle page/modal transitions respecting prefers-reduced-motion; accessible labels on every checkbox control; responsive tables with sticky first/action columns where needed.

## Data-access rules

- In SQL this is two joins; never store permissions on the user row or in tokens:
  roles = SELECT r.name FROM user_roles ur JOIN roles r ON r.id=ur.role_id WHERE ur.user_id=?
  permissions = SELECT DISTINCT p.key FROM user_roles ur JOIN role_permissions rp ON rp.role_id=ur.role_id JOIN permissions p ON p.id=rp.permission_id WHERE ur.user_id=?
- Use transactions for every replace-set write. Use DB unique/FK constraints as the real enforcement; also pre-check in handlers to return clean 409/400 codes.
- Validate all write bodies server-side (schema validation with field-level errors). Client validation is UX only.

## Tests & acceptance criteria

Backend unit tests: effective-permission union across multiple roles; wildcard (`*`, `resource:*`) matching; `:own` scope derivation and fail-closed NO_OWNED_RECORD; access token contains NO permissions claim; refresh tokens use a different secret; replace-set diff correctness.
API tests: login/refresh/logout/me flows; 401 without token; 403 without permission; duplicate role/email/permission 409s; ROLE_IN_USE and PERMISSION_IN_USE on delete; UNKNOWN_ROLE/UNKNOWN_PERMISSION 400s; SELF_DEMOTE_BLOCKED; employee-scoped list returns only own rows even with ?owner_id=others; forged owner_id on create is rejected.

Frontend/E2E check: admin logs in → Matrix: select role, search filters columns, select-all square checks a whole resource, Save → Audit tab shows one entry per changed permission with before/after; Reset after edits restores values and adds NO audit entry. Employee logs in → sees own records only, no Access Control nav. Token expiry: with a 1-minute access TTL, the next API call gets 401 → silent refresh → retry succeeds and the session continues.

## Output format

1. Architecture summary + data model + API table (endpoint, permission required, errors).
2. File tree, then complete code file by file (no placeholders, no TODOs).
3. Seed/demo accounts and how to run everything locally (commands + required env vars by name only).
4. Test commands and results. State limitations honestly (e.g. stateless refresh tokens are not revoked on logout unless a denylist is added).

Forbidden shortcuts: permissions in JWT or localStorage as source of truth; plain-text passwords; deny/override rules; permission hierarchy levels; per-user permission rows bypassing roles; silently deleting in-use roles/permissions; treating frontend hiding as security.
