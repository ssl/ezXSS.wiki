# FAQ and troubleshooting

Common questions when running ezXSS 5.0 for authorized testing. If your problem is not here, check the page for the feature you are using, such as [Payloads](Payloads), [Reports](Reports), or [Alerts](Alerts).

## Payloads

### My payload does not fire / no report arrives

A report only appears when the script runs in a browser and reaches your server. Work down the chain:

1. **Is it executing?** If the target page encodes, strips, or sanitizes your input, the script never runs. Inject against a page you control and watch for a report; if that works but the real target does not, the input is filtered on the target side.
2. **Is the callback delivered?** The payload POSTs to `https://yourdomain.example/callback`. A CSP can block it - the beacon fallback still recovers partial data (below).
3. **Is a filter dropping it?** A payload's allow/deny origin lists cause the server to drop non-matching reports silently. If reports stop after you add a filter, loosen or remove it on the [Payloads](Payloads) page.

### CSP is blocking the payload

When a CSP blocks the normal callback, ezXSS fires beacons across resource channels (image, connect, style, font, script, media, manifest, report), controlled by the `beacon_fallback` setting (on by default). Whichever arrive tell you which CSP directives the target allows, and the image and connect channels carry a small core signal (identifier, origin, URI, truncated cookies). Full page data (DOM, storage, screenshot) still needs the normal callback. See [Payloads](Payloads).

### Which browsers does the payload work in?

Essentially any browser that runs JavaScript, including very old ones (Chrome 1+, IE 6+, Firefox 1+, Opera 10+, Safari 4+). Only screenshots are limited: they use `html2canvas` and need a reasonably modern browser. On old browsers the screenshot is empty and everything else is still collected.

### Where should I inject the payload?

Anywhere stored input is later rendered unescaped into a page a privileged or internal user opens: support tickets, contact forms, user-agent and referrer logs, admin dashboards, name and profile fields. The [Payloads](Payloads) page lists the exact snippet per field.

## Alerts

### Mail alerts are not arriving (but Discord / Telegram / Slack are)

If other channels work, the pipeline is fine and the problem is mail transport.

1. **Is a recipient set?** Mail is sent only when `alert-mail` is on with at least one recipient. Check the [Alerts](Alerts) page.
2. **PHP `mail()` vs SMTP.** Default PHP `mail()` hands off to the server's local MTA; with no working MTA nothing is delivered and there is no error, and its sender header is often spam-filtered - check spam first. SMTP connects directly to your provider and is far more reliable; if it fails ezXSS falls back to `mail()`, so it is safe to try.
3. **Send a test alert.** The [Alerts](Alerts) page sends a sample through your channels. If the test mail never arrives but a test Discord does, the failure is specific to mail.

### Configuring SMTP

SMTP is used only when enabled and a host is set:

```
smtp_enabled   on
smtp_host      smtp.yourprovider.example
smtp_port      587          (defaults to 587 if unset)
smtp_security  tls          (one of: none, tls, ssl)
smtp_username  your-login   (blank for an unauthenticated relay)
smtp_password  your-secret
smtp_from      alerts@yourdomain.example
```

`tls` uses STARTTLS (port 587), `ssl` uses implicit TLS (port 465), `none` sends in the clear. A blank `smtp_from` becomes `ezxss@<your host>`. Any SMTP error falls back to PHP `mail()`.

### The DOM in my alert is cut off

The `dompart` setting caps how many DOM characters an alert includes; longer DOMs are truncated with a note to view the full one on the report. The complete DOM is always kept on the report. See [Reports](Reports).

## Reports

### I keep getting duplicate reports

By default ezXSS stores and alerts on every callback, and the same script fires on every page load. Two settings control de-duplication, both default to `1`:

- `filter-save = 0` - a duplicate is not stored again.
- `filter-alert = 0` - a duplicate does not trigger an alert.

Set `filter-save = 0` to store once but keep alerting, `filter-alert = 0` to keep every hit but alert only on the first, or both `0` to drop duplicates entirely. Adjust these on the [Alerts](Alerts) page or in [Configuration](Configuration).

### Spider / extra pages never alert

Collected sub-pages (from extra pages or the spider) are saved and shown with the main report but never fire alerts, so one page load does not flood you. This is intended. See [Sessions and persistent mode](Sessions-and-persistent-mode) and [Payloads](Payloads).

### Screenshots are missing or not saving

- **Client side.** Screenshots render in the browser with `html2canvas`, only when enabled on the payload. If the browser is too old or capture throws, the field is left empty and the rest of the report is still sent. (Firefox can render extra whitespace compared to Chromium.)
- **Server side.** The `storescreenshot` setting controls storage. `0` (default) writes a file under `assets/img/` - the web server needs write permission there or the image is dropped. `1` stores base64 in the database, avoiding permissions but making rows larger.

If screenshots never save, confirm the payload has them enabled, then check `assets/img/` permissions. See [Configuration](Configuration).

### Large reports or screenshots are truncated

An unusually large DOM or screenshot can exceed your PHP limits (`post_max_size`, `memory_limit`). If big reports arrive empty while small ones are fine, raise those limits. See [Installation](Installation).

## Reverse proxy and Cloudflare

- **Client IP.** Behind a proxy the client address arrives in a forwarded header. If reports show the proxy's IP, make sure your proxy sets the header and your deployment trusts it. Only trust forwarded headers when actually behind a proxy you control, since a client can otherwise spoof them.
- **Asset caching.** Cloudflare edge-caches static assets under `/assets`. After a panel change, cache-bust (append `?x=<random>`) or check the origin to confirm you see the new file. The callback and beacon endpoints are dynamic and not cached.

If payloads load over `http://` but not `https://`, that is the browser's mixed-content rule: the instance needs a valid certificate. See [Installation](Installation).

## Access control: IP lock

Set `IP_LOCK=true` in `.env` and list addresses in `ALLOWED_IPS` (comma-separated, exact or prefix) to restrict who can reach the panel and API, gating the instance at the network level before login. Leave `IP_LOCK=false` (default) to allow access from anywhere. The separate `PANEL_DOMAINS` key limits which hostnames may serve the `/manage` panel. See [Configuration](Configuration).

## The kill switch

ezXSS has a platform-wide kill switch for ending an engagement fast. When armed, every surface (payloads, `/callback`, `/beacon`, shared reports, the panel) returns 404 or a blank page at once. If your whole install suddenly goes dark, the kill switch is probably armed, not broken.

Arm it from an authenticated session by setting the unlock password on the kill-switch setting. While armed, the only request that gets through carries the password:

```
https://yourdomain.example/?pass=a-long-unlock-password
```

The password is never returned by the settings API, so record it before arming; if you lose it you must clear the stored value in the database directly. Arming also locks you out of the panel until you clear it.

## Install and database

- **The install screen reappears.** The instance counts as installed only when both the schema and an admin account exist. If the screen returns, the app likely cannot reach the database - re-check `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS` in `.env`. See [Installation](Installation).
- **Blank page or raw error.** Temporarily set `DEBUG=true` in `.env` to see the PHP error, fix it, then set it back.
- **Source files are downloadable.** Your web server is not routing through `init.php`. On Apache, enable `mod_rewrite` and set `AllowOverride All`; on NGINX, confirm the `rewrite ^ /init.php` rule and the dotfile deny block. See [Installation](Installation).

## General troubleshooting

1. Reproduce against a page you control to separate target-side filtering from ezXSS.
2. Check your payload's allow/deny filters; they drop reports silently.
3. Confirm the kill switch is not armed.
4. Use the test alert to prove your channels, then narrow to the failing one.
5. Review your PHP error log and web server log for the callback, mail, and screenshot paths.
