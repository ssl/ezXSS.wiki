# Configuration

ezXSS is configured in two places:

1. **The `.env` file** - read once at startup: database, public domain, access control. Changing these means editing the file on the server.
2. **Dashboard settings** - everything on the **Settings** screen, stored in the database and changeable any time. Fields auto-save as you edit; there's no Save button.

For first-time setup see [Installation](Installation).

---

## The `.env` file

Lives in the project root. The real file is gitignored and isn't uploaded by the deploy tooling, so secrets stay out of version control. Start from `.env.example`; any key you omit falls back to a default, so a minimal `.env` only needs what differs.

```ini
# Application
DEBUG=false            # detailed errors - keep false on any reachable install
DOMAIN=localhost       # public hostname; builds payload callback URLs
TIMEZONE=UTC           # PHP process timezone (report display is set separately)

# Database (MySQL / MariaDB) - must already exist; ezXSS creates the tables
DB_HOST=localhost
DB_PORT=3306
DB_NAME=ezxss
DB_USER=root
DB_PASS=
DB_CHARSET=utf8mb4

# Access control
IP_LOCK=false          # when true, restrict access to ALLOWED_IPS
ALLOWED_IPS=           # comma-separated IPs, matched exactly or by prefix

# Authentication
SESSION_TTL=604800     # panel token lifetime in seconds (default 7 days)
PANEL_DOMAINS=         # extra hosts (no scheme) allowed to serve the panel
PANEL_PATH=manage      # URL segment the admin panel is served under (default manage)

# Reverse proxy
TRUST_PROXY=false      # trust CF-Connecting-IP / X-Forwarded-For for client IP

# Docker / port mapping
HTTP_PORT=80           # host port for HTTP (Docker only)
HTTPS_PORT=443         # host port for HTTPS (Docker only)
INSTALL_CERTIFICATE=false  # attempt Let's Encrypt cert on boot (Docker only)
```

### Panel domain allow-list

The admin panel is served under `PANEL_PATH` (default `manage`, so `/manage` - every `/manage` path in this wiki means that segment) on `DOMAIN` plus the comma-separated `PANEL_DOMAINS`; any other host gets a generic "Panel unavailable" page. The same list drives which origins the admin API answers for CORS.

- `localhost`, `127.0.0.1`, and `::1` always work, so local development is never locked out.
- If no real host is configured, the gate is off and the panel serves anywhere. Set a real `DOMAIN` to turn it on.

### Reverse proxy (`TRUST_PROXY`)

When ezXSS runs behind a reverse proxy (Cloudflare, nginx, a load balancer), the client IP arrives in a forwarded header instead of the direct connection. Set `TRUST_PROXY=true` to read the real IP from `CF-Connecting-IP` (Cloudflare) or `X-Forwarded-For`. Only enable this when actually behind a proxy you control - otherwise a client can spoof their IP.

A locked-down example:

```ini
DOMAIN=xss.example.com
PANEL_DOMAINS=panel.example.com
TRUST_PROXY=true
IP_LOCK=true
ALLOWED_IPS=203.0.113.4,198.51.100.0
```

The admin API answers cross-origin only from allowed panel domains. Server-side callers like curl send no `Origin` and are unaffected; the public surface (payloads, `/callback`, report shares, beacons) uses open CORS. See [API](API).

---

## Settings: System tab

Holds the Instance and Storage cards. Managing settings needs the `settings.manage` capability (admins have it by default).

![](images/settings-system.png)

**Theme** - the instance-wide default panel theme (**Classic**, **Light**, **Carbon**, **Ocean**); the default is **Classic**. It doesn't override a theme a user picked for their own account.

**Timezone** - the zone used to render report timestamps in the panel. Usually set to the same zone as the `.env` `TIMEZONE`.

**Report filter** - how duplicate reports are handled. A duplicate is a report whose selected key fields all match one already seen.

| Option | Behaviour |
| --- | --- |
| **Save all, alert all** | Keep and alert on every report. (Default.) |
| **Save all, alert non-duplicates** | Keep every report, alert only on the first of each. |
| **Save non-duplicates, alert all** | Store only the first of each, alert on every one. |
| **Save + alert non-duplicates only** | Store and alert on non-duplicates only. |

The non-duplicate options help when a single injection fires repeatedly and you don't want to be flooded.

**Duplicate detection columns** - which fields must all match for two reports to count as the same. Selectable:

```
uri, ip, referer, useragent, cookies, payload, origin, dom
```

Narrow the set (say `origin` and `uri` only) to collapse more reports into one; widen it to keep more distinct.

**Compress stored data** - gzip-compresses stored report and session blobs: smaller database, slightly more CPU. Off by default, and applies only to newly stored data.

**Self-registration** - lets visitors create their own (always non-admin) account from a public signup page. Off by default. When on, two options appear:

- **Signup mode** - **Public** (anyone who reaches the page) or **Require signup code** (visitor enters a code you distribute).
- **Signup code** - used only in code mode. Type a new one to set it, or leave blank to clear.

When on, the login page links to `/manage/register`. For what those accounts can do, see [Users and permissions](Users-and-permissions).

**Kill switch** - an emergency control that takes the entire platform dark. While armed, every surface (payloads, callbacks, beacons, shares, and the panel) returns a bare `404`, so the install looks like it doesn't exist. Arm it with an unlock password; to resume serving, visit any URL with `?pass=` appended:

```
https://xss.example.com/?pass=your-kill-switch-password
```

Since the panel is also dark while armed, that URL is the only way back in - record the password before arming.

### Storage card

- **Store screenshots** - **Save to disk (`assets/img`)** (smaller database; the directory must be web-server writable and in your backups) or **Store in database** as base64 (simpler backups, larger database). Disk is the default. Capture itself is off until enabled per payload.
- **Inline-DOM size limit** - DOMs over this many bytes are fetched on demand when you open a report; smaller ones render inline. `0` means always inline. Default `2097152` (2 MB).
- **Max callback size (KB)** - reports larger than this split their DOM and screenshot into follow-up requests, so a proxy body limit (for example Cloudflare's) isn't hit. `0` disables splitting.

---

## Settings: Payload defaults tab

The instance-wide gates for what payloads may do. Every payload is bounded by these: a global toggle set to off can't be overridden by an individual payload. See also [Payloads](Payloads).

![](images/settings-payload.png)

- **Allowed data** - the collectable data types (URL, IP, referer, user-agent, cookies, localStorage, sessionStorage, DOM, origin, screenshot, CSP data). Turn one off and no payload can capture it.
- **Allowed behaviour** - advanced behaviours payloads may use: **Persistent mode** (see [Sessions and persistent mode](Sessions-and-persistent-mode)), **Page spider**, **CSP-bypass beacons**, **Custom JavaScript**, **Extract extra pages**, **Allow / deny filters**, and **Extensions**. Each is a master switch.
- **Injected JavaScript** - instance-wide custom JS run before and after the report is sent.
- **Injected extensions** - which enabled [extensions](Extensions) merge into every payload.

These pair with per-user advanced-behaviour capabilities; see [Users and permissions](Users-and-permissions).

---

## Settings: Logs tab (admin only)

The audit log. Pick which categories to record (**Sign-ins**, **Report actions**, **Payload changes**, **User & account changes**, **Settings changes**, **Alerts sent**); each is off until switched on. The table is filterable by user, category, date range, and free-text search.

![](images/settings-logs.png)
