# Reports

A **report** is the record ezXSS stores every time one of your payloads fires. When the injected payload runs in a browser that loaded a vulnerable page, it collects details about that page and the browser and sends them back, where they become a report you can read, search, share, and archive. A no-JS CSP probe or a connect-blocked beacon can also create one without any script running (see [CSP beacons and no-JS probes](#csp-beacons-and-no-js-probes)).

> ezXSS is for **authorized** security testing and research only. Here, "target" means the app you are testing, "the vulnerable page" is where your payload ran, and "the affected user" is the browser session it ran in.

![The reports list](images/reports-list.png)

## What a report captures

- **Payload** - the identifier of the payload that fired (the list shows the host part only).
- **URL** - the address of the vulnerable page.
- **IP** - the affected user's IP address.
- **Referer** - the page that linked to the vulnerable page.
- **User agent** - the browser's `User-Agent`, also shown as a compact "Browser - OS" summary.
- **Cookies** - the page's **non-`HttpOnly`** cookies (`HttpOnly` cookies are invisible to JavaScript and never captured).
- **Origin** - the host of the vulnerable page.
- **Local storage** / **Session storage** - stored as JSON.
- **DOM** - the full HTML of the page when the payload ran (see [DOM handling](#dom-handling)).
- **Screenshot** - a rendered image of the page, if captured.
- **Extra data** - any custom fields your payload adds (see [Extra custom data](#extra-custom-data)).
- **Time** - when the report arrived.

### Collected pages (spider)

A payload can walk same-origin links and fetch a fixed list of extra pages (see [Payloads](Payloads)). Each collected sub-page arrives as its **own report** with a `Referer` beginning `Collected page via https://...`. These **never trigger alerts**, so a running spider does not flood you with notifications - only the original fire alerts.

### Extra custom data

The **extra** field holds anything your payload's custom JavaScript or an [extension](Extensions) collects - extracted links, API responses, notes. ezXSS renders it as readable fields rather than raw JSON: scalar values as labelled rows, nested objects as a key/value grid, and base64 image data URLs inline as images (with the raw string available to copy). Empty objects and arrays are skipped.

## Viewing a report

Click any row to open the detail screen: an **Information** card with every captured field, an optional **Screenshot** card, and an actions toolbar with **Delete**, **Archive / Unarchive**, and **Share**.

![A report detail view](images/report-detail.png)

Single-line fields have a copy button; multi-line fields sit in read-only text areas with a copy control in the header. Two extras:

- **Copy cookies as JSON** - parses the cookie string into an object and copies it, ready to paste into a browser extension or request tool.
- **Render HTML DOM** - opens the captured HTML in a new tab from an in-memory blob (not served from your instance), so scripts and remote resources in the captured page do not run against your panel.

### DOM handling

The **DOM** is the complete HTML of the vulnerable page at the instant the payload ran. A normal-size DOM is shown inline. If it is larger than the `dom_threshold` setting (**2 MB by default**), it is not loaded inline - you see its size and a **Download DOM** button that streams the full HTML as `report-<id>-dom.html`.

### Screenshot handling

If a screenshot was captured, it appears in its own card. By default the image is written to a file under `assets/img/` and loaded from `/assets/img/report-<name>.png`; with the `storescreenshot` setting on, it is stored in the database as base64 and shown inline. Deleting a report also deletes its on-disk screenshot file.

## The reports list

The main **Reports** screen is a paginated, searchable table (25 per page). Each row shows the URL plus a responsive set of columns; click a row to open it, or use the checkboxes for bulk actions.

- **Inbox / Archived** - a segmented control switches between active reports (default) and archived ones. Archiving just moves a report out of the inbox; it stays fully searchable and shareable.
- **Search** - matches your text as a substring across payload, URL, IP, referer, user agent, origin, and cookies (not the DOM or storage blobs, which keeps it fast). You can also deep-link a filtered list with `?search=`.
- **Payload filter** - narrows to reports whose captured identifier belongs to a given payload host.
- **Catch-all (unassigned)** *(admin only)* - surfaces reports tied to no current payload, for example ones that arrived under a payload you later deleted. When it has results, a notice suggests creating a payload for those domains, or deleting the ones you do not need.
- **Bulk actions** - select rows to reveal the **with selected** bar, with **Delete** and **Archive**. Deleting asks for confirmation and cannot be undone.

## Duplicate detection

To avoid storing or alerting on the same fire twice, ezXSS can detect duplicates by comparing a configurable set of columns (by default cookies, origin, referer, URL, user agent, DOM, and IP). Two settings decide what happens on a match: whether a duplicate is **stored** again, and whether it **triggers a new alert**. These are usually exposed as a single "Report filter" mode - save all, alert all, or restrict either to non-duplicates. See [Configuration](Configuration) and [Alerts](Alerts).

## Sharing a report

You can hand a report to someone without an ezXSS account with a **public share link**. This needs the share permission and edit access to the report. Open a report, click **Share**, and choose:

- **Columns to include** - pick exactly which fields the link exposes. Nothing else (internal IDs, archive state, metadata) is ever shared.
- **Extra data** - share all of it, or pick individual extra keys.
- **Expires** - 24 hours, 7 days, 30 days, or never.

You get a link like:

```
https://your-instance.example.com/s/<slug>
```

Anyone with the link sees the selected fields with no account, so **treat the link like a password**. The public view at `/s/<slug>` is read-only and never exposes the panel. The dialog lists every active link with **Copy** and **Revoke**; revoking takes effect immediately, and deleting a report removes all its shares.

## Deleting a report

Deleting a report is **permanent and cannot be undone**. It removes the report, its stored blobs, every share link pointing at it, and the on-disk screenshot file. Delete one from its detail screen, or select rows and use the bulk **Delete** action. Both ask for confirmation first.

## CSP beacons and no-JS probes

When a Content-Security-Policy blocks the normal callback, ezXSS has two measurement channels that do not depend on the usual `POST` to `/callback`. Both only measure what the target's browser was allowed to do, on systems you are authorized to test. This is not a guide to bypassing a CSP.

### CSP-bypass beacons

When **CSP-bypass beacons** are enabled on a payload (or the instance default), the served payload injects small resource requests to `/beacon/{type}/{nonce}`. The server replies with an empty, correctly typed resource and records the request; the `nonce` links each beacon to its pageload's report. The `img` channel is the core signal and `connect` can also carry data; `css`, `font`, `js`, `media`, `manifest`, and `report` test their directives without carrying data.

On the report, under `meta.csp`, you see which directives a request arrived for (`permitted`), how many arrivals per channel, the last arrival time, whether the report was `inferred` from a beacon alone, and the beacon's `Sec-Fetch-*` headers for provenance.

When a beacon arrives after the page already filed a normal report, its directive and channel merge into that report. When `connect-src` is blocked but the `img` or `connect` channel still carries the small core signal (payload, origin, URI, a cookie slice) and that data names a real payload, ezXSS creates an **inferred report** from the beacon alone and alerts on it as a real fire, labelled **Inferred from beacon**.

**What a signal does and does not prove.** An arrival proves the browser performed that request type at that moment. It does not prove the exact CSP rule that applied - an extension, prefetch, cache, or service worker can issue a request the page did not make, so check `sec_fetch` and timing first. A missing arrival does not prove something was blocked; the page may simply not have used that channel.

### No-JS probes

A [no-JS probe vector](Payloads#no-js-probe-vectors) fires a plain resource load at `//<identifier>?nj=<char>`, where the single character names a CSP directive. No script runs. Because the request lands on the payload's own URL, ezXSS serves the matching tiny typed resource and routes the hit through normal report ingest (field derivation, duplicate detection, alerts). So a no-JS probe that lands is a **real report**.

On the report, `meta.csp` carries `probe: true` with the tested directive and channel, and the detail view flags it **No-JS probe - `<directive>`**, marked as reached without script execution. Repeats follow the same duplicate-detection settings as any other report.
