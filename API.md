# The JSON API

Everything the panel does goes through the HTTP API under `/api`, so anything you can click you can also script. The panel has an always-current built-in reference under **API docs** in the navigation; this page mirrors it.

> Tokens give programmatic access to collected data - treat them like any other credential, and only test applications you are authorized to test.

![The built-in API docs screen](images/api-docs.png)

## Base URL and routing

```
https://your-ezxss-host/api/<group>/<action>/<params...>
```

- `<group>` is the resource area (`reports`, `sessions`, `payloads`, ...).
- `<action>` defaults to the group's main call, so `GET /api/reports` and `GET /api/reports/index` are the same.
- `<params...>` are positional, such as an id: `GET /api/reports/get/92`.

The HTTP method matters - many endpoints share a path (`GET /api/payloads` lists, `POST /api/payloads` creates). The wrong method returns `405`.

## Authentication

Every endpoint except the public and first-run ones needs a bearer token:

```
Authorization: Bearer <your-token>
```

- **Session tokens** - issued by `POST /api/auth/login` (default lifetime 7 days).
- **API keys** - long-lived tokens for use outside the panel, managed under `/api/apikeys`. The raw key is shown once at creation.

With 2FA enabled, login returns a one-time `challenge` instead of a token, completed via `POST /api/auth/twofa`. Verify a token any time with `GET /api/me`.

## The response envelope

Every `/api` response, success or failure, has the same shape:

```json
{
  "success": true,
  "data": { },
  "error": null,
  "meta": { "pagination": { "total": 0, "page": 1, "per_page": 25, "pages": 0 } }
}
```

- `data` holds the result on success, `null` on error; `error` is the reverse.
- List endpoints add a `pagination` block in `meta`. Page with `page` (default 1) and `per_page` (default 25, max 200).
- Check `success` rather than assuming `200`. Status codes: `401` not authenticated, `403` not allowed, `404` not found, `405` wrong method, `409` conflict, `422` validation error, `429` rate limited, `503` database unavailable.
- When you send a body, use `Content-Type: application/json`.

## Endpoints by area

`{id}` is a positive integer. Capability requirements are noted where they apply; otherwise any valid bearer token works. See [Users and permissions](Users-and-permissions).

### Session and 2FA

| Method and path | What it does |
| --- | --- |
| `POST /api/auth/login` | Verify credentials; returns a session token, or a 2FA challenge. No auth. Rate-limited. |
| `POST /api/auth/twofa` | Complete a pending 2FA challenge and receive the token. |
| `POST /api/auth/logout` | Revoke the current bearer token. |
| `POST /api/auth/enable2fa` | Two-step TOTP enable. Step 1 (no body) returns `{ secret, otpauth_uri }`; step 2 `{ secret, code }` confirms. |
| `POST /api/auth/disable2fa` | Disable 2FA. Needs a valid TOTP code or the account password. |

### Account, notepad, and API keys

| Method and path | What it does |
| --- | --- |
| `GET /api/me` | The current user, token type, and effective capability map. |
| `GET /api/account/notepad` | Read your personal notepad (max 50 000 characters). |
| `POST /api/account/notepad` | Save your personal notepad `{ notepad }`. |
| `GET /api/apikeys` | List your API keys (never the raw key or hash). |
| `POST /api/apikeys` | Create a named key (`{ name, ttl? }`). Returns the raw token once. `ttl` in seconds, `0`/absent = no expiry. |
| `DELETE /api/apikeys/delete/{id}` | Revoke one of your own keys. |

### Users and roles (`user.manage`)

Self-service cannot change the caller's own role or capabilities.

| Method and path | What it does |
| --- | --- |
| `GET /api/users` | List all users. `?all=1` for the full unpaginated list. |
| `POST /api/users` | Create a user: `{ username, password, role?, permissions? }`. |
| `GET /api/users/get/{id}` | One user plus the effective capability map (or self). |
| `POST /api/users/update/{id}` | Admin: change `role` / `permissions` / `username` / `banned`, or reset `password`. Self: change own `password` (needs `current_password`). |
| `DELETE /api/users/delete/{id}` | Delete a user (reassigns their payloads to you). Refuses yourself or the last admin. |
| `GET /api/users/roles` | List roles with capability maps and flags. |
| `POST /api/users/roles` | Create a role (`{ name, permissions }`). |
| `POST /api/users/roles/{name}` | Save a role's preset (`{ permissions }`). |
| `DELETE /api/users/roles/{name}` | Delete a custom role (its users move to `user`). |

### Sharing (per-resource access)

`{table}` is `payloads` or `reports`. Owner-or-admin only (a user with `payload.share` may manage any payload).

| Method and path | What it does |
| --- | --- |
| `GET /api/share/get/{table}/{id}` | List who has access plus the global-access flag. |
| `POST /api/share/set/{table}/{id}` | `{ action, username?, access_type? }` where `action` = `add_user` \| `remove_user` \| `change_access` \| `make_global` \| `remove_global`. |

### Payloads

Access = ownership or a share grant; admins see all. Create needs `payload.create`.

| Method and path | What it does |
| --- | --- |
| `GET /api/payloads` | List payloads you own or can access. `q` filters by identifier (substring match). `page` and `per_page` paginate; users with `payload.viewall` can add `user` to narrow to one owner. |
| `POST /api/payloads` | Create a payload (`{ payload \| identifier }`). |
| `GET /api/payloads/get/{id}` | Full assembled config for one payload. |
| `POST /api/payloads/update/{id}` | Update config `{ collect?, customjs?, customjs2?, extensions?, persistent?, spider?, beacon? }`. Globally disabled behaviours are rejected (`422`). |
| `DELETE /api/payloads/delete/{id}` | Delete a payload (reports are kept under the catch-all). |
| `POST /api/payloads/addpage/{id}` | Add an extract page (`path` must start with `/`). |
| `DELETE /api/payloads/deletepage/{id}/{pageId}` | Remove a page. |
| `POST /api/payloads/addfilter/{id}` | Add a domain filter (`{ domain, type: allow\|deny }`). |
| `DELETE /api/payloads/deletefilter/{id}/{filterId}` | Remove a filter. |
| `POST /api/payloads/reassign/{id}` | Reassign a payload to another owner (`{ user }`). Admin only. |

### Reports

Reading needs `report.view` plus view access; archive/delete need edit access; shares need `report.share` + edit access.

| Method and path | What it does |
| --- | --- |
| `GET /api/reports` | Paginated, searchable list. Query: `page`, `per_page`, `search`, `payload`, `archive`. |
| `GET /api/reports/get/{id}` | Full report detail. A very large DOM is omitted inline; fetch it from the dom route. |
| `GET /api/reports/dom/{id}` | Download the full captured DOM as a text attachment. |
| `POST /api/reports/archive/{id}` | Toggle the archive flag. |
| `DELETE /api/reports/delete/{id}` | Delete the report plus its data, shares, and screenshot. |
| `POST /api/reports/share/{id}` | Create a public share exposing selected columns: `{ columns[], obfuscate_ip?, expires_at? }`. Returns the `/s/{slug}` URL. |
| `GET /api/reports/shares/{id}` | List a report's active shares. |
| `DELETE /api/reports/shares/delete/{shareId}` | Revoke a share. |
| `GET /api/reports/stats` | Cached global aggregates. Admin. |

### Sessions and console

Access inherits the session's payload: viewing needs view access, commands need edit access. See [Sessions and persistent mode](Sessions-and-persistent-mode).

| Method and path | What it does |
| --- | --- |
| `GET /api/sessions` | Paginated grouped listing, scoped by payload access. Query: `page`, `per_page`, `search`, `payload`, `archive`. |
| `GET /api/sessions/get/{id}` | One session group. |
| `GET /api/sessions/requests/{id}` | The group's request/navigation history. |
| `GET /api/sessions/request/{requestId}` | One request row in full. |
| `POST /api/sessions/archive/{id}` | Toggle the archive flag. |
| `DELETE /api/sessions/delete/{id}` | Delete the group plus its data and console rows. |
| `GET /api/sessions/count` | Number of groups a filter resolves to. Query: `archive`, `payload`, `search`, `seen_within`, `seen_before`. |
| `GET /api/sessions/payloads` | Distinct payload identifiers that have sessions. |
| `POST /api/sessions/bulk` | Archive/unarchive/delete many groups by `ids` or by a `scope` filter. |
| `POST /api/console/execute/{id}` | Enqueue a raw-JS console command for the group. |
| `GET /api/console/list/{id}` | List queued and already-sent commands. |
| `GET /api/console/output/{id}` | The group's aggregated console output. |
| `POST /api/console/proxy/{id}` | Start the reverse proxy: `{ ipport, passorigin?, autoreconnect? }`. |
| `POST /api/console/kill/{id}` | Enqueue `ez_stop()` to stop the persistent client. |
| `POST /api/console/killreconnect/{id}` | Drop the client's auto-reconnect flag. |
| `POST /api/console/bulk` | Enqueue a command or action to many groups: `{ action, ids?, scope?, command? }`. |

### Alerts

Own destinations are per-user; global rows and master switches need `settings.manage`. See [Alerts](Alerts).

| Method and path | What it does |
| --- | --- |
| `GET /api/alerts` | Your own destinations and per-row enable. |
| `POST /api/alerts` | Update your own destinations. |
| `GET /api/alerts/settings` | Global destinations, method master switches, callback URL. `settings.manage`. |
| `POST /api/alerts/settings` | Update global destinations and master switches. `settings.manage`. |
| `POST /api/alerts/test` | Send a test alert to your own destinations. |
| `POST /api/alerts/chatid` | Resolve a Telegram bot token to its chat id. |

### Extensions (`settings.manage`)

See [Extensions](Extensions).

| Method and path | What it does |
| --- | --- |
| `GET /api/extensions` | List extensions (metadata only). |
| `POST /api/extensions` | Create an extension. |
| `GET /api/extensions/get/{id}` | One extension including its code. |
| `POST /api/extensions/update/{id}` | Update editable fields. |
| `DELETE /api/extensions/delete/{id}` | Delete an extension. |
| `POST /api/extensions/toggle/{id}` | Toggle the enabled flag. |
| `POST /api/extensions/install` | Install from a GitHub/Gist URL `{ url }`. |
| `GET/POST /api/extensions/remote/{id}` | GET checks for a newer version; POST applies it. |

### Settings (`settings.manage`)

See [Configuration](Configuration).

| Method and path | What it does |
| --- | --- |
| `GET /api/settings` | Read all settings plus an `available` block of options. |
| `POST /api/settings/update` | Validate and persist only the fields in the body. |
| `POST /api/settings/killswitch` | Arm the kill switch `{ password }`. While armed every request 404s until any URL is visited with `?pass=<password>`. |

### Dashboard and logs

The dashboard needs `report.view` and scopes to the caller; the audit log is admin-only.

| Method and path | What it does |
| --- | --- |
| `GET /api/dashboard` | The dashboard stat tiles. |
| `GET /api/dashboard/common` | Top-10 `{value,count}` for one field (`origins\|ips\|cookies\|browsers\|payloads`). |
| `GET /api/dashboard/version` | Current vs latest ezXSS version. |
| `GET /api/logs` | Paginated audit log (newest first). Admin. Each entry carries `user_id` and `username` (`null` when the user no longer exists). |

### System and lifecycle

Status/install/update stay reachable before the instance is installed so the first-run screens can drive setup.

| Method and path | What it does |
| --- | --- |
| `GET /api/ping` | Liveness probe. Returns `"pong"`. No auth. |
| `GET /api/status` | Instance state `{ state, version, theme, signup, signup_code_required }`. No auth. |
| `POST /api/register` | Create a non-admin account (when signup is enabled). Rate-limited. No auth. |
| `GET /api/install` | `{ installed: bool }` for the first-run UI. No auth. |
| `POST /api/install` | One-time installer: run migrations, seed settings, create the first admin. Refuses once installed. |
| `GET /api/update` | `{ current_version, code_version, legacy, pending[], needs_update }`. |
| `POST /api/update` | Apply pending migrations and bump the stored version. Admin. |

### Public surface (outside /api)

No auth, open CORS. The live collector and panel paths the payload and browser use.

| Method and path | What it does |
| --- | --- |
| `GET /` and `GET /{name}` | Serve the assembled payload JavaScript (coupled payload, catch-all, or a named custom payload). Also at `/api/payload`. |
| `POST /callback` | Report-ingest endpoint the served payload POSTs to. Also at `/api/callback`. |
| `GET /s/{slug}` | Public view of a report share (HTML; `/s/{slug}.json` serves the same columns as JSON). Expiry respected (`410` when expired). |
| `GET/POST /beacon/{type}/{nonce}` | CSP-bypass beacon sinks. |
| `GET /manage[/...]` | The admin panel shell. Its data calls go through the authenticated `/api` surface. |

## End-to-end example

```bash
export EZXSS_TOKEN="your-api-key"
export EZXSS_HOST="https://your-ezxss-host"

# Confirm the token works and see what it can do
curl -s "$EZXSS_HOST/api/me" -H "Authorization: Bearer $EZXSS_TOKEN"

# Fetch the first page of reports
curl -s "$EZXSS_HOST/api/reports?per_page=10" -H "Authorization: Bearer $EZXSS_TOKEN"

# Read one report in full
curl -s "$EZXSS_HOST/api/reports/get/92" -H "Authorization: Bearer $EZXSS_TOKEN"
```

Read `.data` (and `.meta.pagination` on list calls), and check `.success` before trusting the result.
