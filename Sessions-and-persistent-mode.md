# Sessions and persistent mode

Normally a payload fires once, sends a [report](Reports), and stops. Persistent mode keeps it running in the affected tab instead: it follows the user from page to page, mirrors their browser console, and lets you push JavaScript into that live session on demand. Everything from one browser on one site is grouped into a **session** you drive from the **Sessions** screen.

Only use persistent mode against applications and users you are authorized to test.

## Turning it on

A payload serves the persistent module only when **both** switches are on:

1. The instance-wide **Persistent mode** toggle under **Settings -> Payload defaults -> Allowed behaviour** (admin only). This is the master kill-switch for the whole feature.
2. The payload's own persistent flag, set when you create or edit it on the [Payloads](Payloads) screen.

If the global switch is off, no payload goes persistent, whatever its own flag says. You also need the persistent capability on the payload (see [Users and permissions](Users-and-permissions)).

A live session heartbeats your server every 5 seconds to stay alive, and sends a full ping - the latest console output plus the next queued command - every 30 seconds. When you queue a command, the next heartbeat triggers an immediate ping, so pickup is usually within a few seconds. When the user closes the tab or leaves the origin, the heartbeats stop and the session goes quiet - its collected data stays.

## The Sessions screen

Open **Sessions** from the main menu. The left pane is a filterable list of sessions; the right pane shows the detail, live console, and request history for the one you pick.

![](images/sessions.png)

Each row is one browser on one origin and shows its origin, detected browser, and how many page harvests it has collected. A session is marked **live** when it pinged in the last 45 seconds; otherwise it shows when it was last seen (`12m ago`).

Filter and find sessions with:

- **Active / Archived** - archived sessions are hidden from the default view but keep all their data.
- **Payload filter** - narrow to one [payload](Payloads). Admins also get a **Catch-all (unassigned)** option for orphaned sessions (see below).
- **Search** - free text over origin, IP, and user-agent.

Tick rows to select them, or use **Select more** to resolve a whole bucket on the server (everything matching the filter, online now, active in the last hour, stale, and so on) without paging through the list. Once something is selected, an action bar appears: **Archive**, **Kill reconnect**, **JS-eval...**, **Kill**, and **Delete** on the Active tab; **Unarchive** and **Delete** on Archived. Sessions you lack access to are skipped and reported back rather than failing the batch.

### The live console

Pick a session to open its console.

![The live console with a session selected](images/sessions-console.png)

The top half is the captured browser console output, refreshed every couple of seconds. The bottom half is an input box: type JavaScript, press Enter to queue it (toggle **Multiline** for a bigger editor, Ctrl/Cmd+Enter to send).

A queued command does not run instantly - it is delivered on the session's **next ping**; a heartbeat triggers one right away, so allow a few seconds. Anything it `console.log`s shows up in the output above.

```js
alert(document.domain)
document.cookie
fetch('/account', {credentials:'include'}).then(r=>r.text()).then(t=>console.log(t))
```

To run the same command across many sessions at once, select them and use the **JS-eval...** bulk action, which shows how many sessions it will reach before you confirm.

### Request history

Below the console is the trail of pages the affected user visited in that tab while the payload ran, newest first. Click any entry to open the full capture for that page: URI, IP, referer, user-agent, cookies, DOM (with a "render as a page" option), `localStorage`, `sessionStorage`, and the console output at that point. When there are more than 20, a **View all N requests ->** link opens a searchable, paginated page for the session.

### Archive, kill, delete

- **Archive / Unarchive** - just an organizational flag; the data is untouched, and a session that pings again un-archives itself.
- **Kill** - stops persistent mode in the affected tab. It stops pinging and following navigation, but the tab stays open and nothing already collected is lost.
- **Kill reconnect** - drops the saved auto-reconnect flag so a [reverse proxy](#reverse-proxy-ezproxy) does not reopen on the next page load. It does not stop persistent mode itself.
- **Delete** - permanently removes the whole session and its data. This cannot be undone.

Viewing a session needs **view** access to its payload; changing one (archive, kill, delete, queueing commands, starting a proxy) needs **edit** access. Admins see and manage everything.

## Reverse proxy (ezProxy)

The reverse proxy lets you browse the target *as the affected user*, through their live authenticated browser, without ever holding their cookies yourself. It has two parts: `ezProxy.py`, a standalone relay you run, and the persistent session, which on command tunnels requests back through the affected page.

### 1. Run the relay

`ezProxy.py` is a single Python 3.7+ script using only the standard library (nothing to `pip install`). The WebSocket side runs over TLS, so you need a cert and key:

```bash
python3 ezProxy.py serve \
    --host 0.0.0.0 --ws-port 8443 --proxy-port 8080 \
    --cert /path/fullchain.pem --key /path/privkey.pem \
    --hostname proxy.example.com
```

Pass `--use-login` (with `--user` / `--password`) to require HTTP Basic auth on the proxy port. The `serve` relay itself needs no API token.

### 2. Tell a session to connect

From a live session's detail pane, click **Proxy**, enter the relay's **WebSocket** host:port (`proxy.example.com:8443`), and choose:

- **Pass origin** - also expose the tunnel under the session's own origin, not just its client-id hostname.
- **Auto reconnect** - reopen the proxy automatically after page reloads.

Starting it queues a connect command, delivered on the next ping. You can do the same from the command line, handy for scripting. These call the authenticated [API](API), so they need an [API key](Users-and-permissions) whose owner has edit access to the session's payload:

```bash
EZXSS_API_URL=https://ezxss.example.com \
EZXSS_API_TOKEN=<api-key> \
python3 ezProxy.py connect --client <clientid> --ipport proxy.example.com:8443

EZXSS_API_TOKEN=<api-key> python3 ezProxy.py kill --client <clientid>
```

### 3. Browse through the session

Point your browser's HTTP proxy at the relay's **proxy** port (`proxy.example.com:8080`), then visit:

```
http://<clientid>.ezxss/
```

Those requests are fetched inside the affected page (carrying its cookies and session) and streamed back to you. With **Pass origin** on, the target's real origin routes through the same session too. If the tab is closed the relay has no client to serve; it picks the session back up when it reconnects.

## The Catch-all group

Sessions are grouped under the payload they fired from. If that payload no longer matches anything configured on the server - deleted, or fired from an identifier no payload covers - the session is orphaned. Admins get a **Catch-all (unassigned)** entry in the payload filter that lists exactly these, so they never silently disappear. It is admin-only: an orphaned session has no payload to grant access through.

## Troubleshooting

- **A session never appears.** Check both persistent switches are on and that the payload actually fired (look in [Reports](Reports) first). With the global switch off, the persistent module is never built into the payload.
- **A session shows but is not live.** "Live" means a ping within 45 seconds. If the user closed or left the tab, pings stop and it goes stale; the data remains.
- **A queued command never runs.** Commands run on the next ping (a heartbeat triggers one immediately), so allow a few seconds, and nothing runs while the session is not live. Each command runs exactly once.
- **The proxy page shows no connected client.** The tab is closed or not connected to the relay. Re-queue the connect command when the session is live, or turn on **Auto reconnect**.
