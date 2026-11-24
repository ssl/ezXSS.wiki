# Upgrading to ezXSS 5.0

ezXSS 5.0 is a full rewrite, but it reads your existing database directly. Any older install, from **1.x all the way through 4.x**, upgrades in place: you point the new code at the same database, open the panel, and run a one-time upgrade. Your reports always carry over, along with whatever else that version stored.

Installing for the first time instead? See [Installation](Installation).

## 1. Back up first

The upgrade rewrites your tables in place and there is no downgrade, so back up the database and files before you start:

```bash
mysqldump --single-transaction --routines -u ezxss_user -p ezxss_db > ezxss-backup.sql
tar czf ezxss-files.tar.gz /path/to/your/ezxss
```

## 2. Run the upgrade

1. **Deploy the 5.0 code** over your old install, keeping the same database host, name, user and password so the new code connects to the same database (see [Configuration](Configuration)).
2. **Open `/manage` in a browser.** ezXSS detects the old database and offers the upgrade instead of a fresh install.
3. **Start the upgrade** and wait for it to finish. On a large database the data move can take a while; don't close the tab.
4. **Log in** (see [What carries over](#3-what-carries-over) for which account to use).

The upgrade is safe to re-run: if it is interrupted, just start it again. It won't touch a database that is already on 5.0.

## 3. What carries over

Everyone keeps their **reports**. The rest depends on where you are coming from.

### Coming from 4.x

- **Accounts, payloads, reports and sessions** all carry over.
- Log in with your **existing username and password**; two-factor carries over too.
- Accounts that were disabled in 4.x come back **banned** (login blocked) - unban them from [Users and permissions](Users-and-permissions).

### Coming from 1.x, 2.x or 3.x

Those releases were single-user and had no payloads, alerts or sessions as separate data, so 5.0 builds those fresh:

- **One admin account is created** from your old login. On **1.x** that keeps your original username; on **2.x/3.x** (which had no username) it becomes `admin`. Your **password carries over** either way.
- **Two-factor and your notepad are not carried over** - set them up again after logging in.
- **Payloads and alerts start empty.** Recreate the payloads and alert channels you want (see [Payloads](Payloads) and [Alerts](Alerts)). Your old reports are kept, but older ones may not be tied to a payload.
- **Old screenshots may not show.** Pre-4.0 saved screenshots as separate image files; the report data carries over, but those old thumbnails may not render. Everything else in the report (DOM, cookies, origin and so on) is intact.

## 4. What's different

Most of this is invisible once you log in, but a few things change across the board:

- **New panel and API.** The panel is now a single-page app at `/manage` with token-based login (see [API](API)).
- **Roles instead of ranks.** Users are now `admin` or `user`, with optional per-user permissions (see [Users and permissions](Users-and-permissions)).
- **No more "Fallback (default)" payload.** Requests that match no payload are now grouped automatically under a catch-all, so the old fallback row is removed. Nothing in your history is lost (see [Reports](Reports)).
- **Old share links stop working.** Shares are stored differently now; recreate any you still need from the report view.

## 5. Check it worked

- Log in and confirm your account and role look right.
- Open a few [Payloads](Payloads) - coming from 4.x, extra pages, filters and collect toggles should be intact; coming from older, create the ones you need.
- Spot-check some older [Reports](Reports) and, if you came from 4.x and use persistent mode, a few [Sessions](Sessions-and-persistent-mode).
- Re-test the [Alerts](Alerts) channels you use.

## Trouble?

- **Upgrade stopped partway?** Start it again - completed steps are skipped.
- **Panel acts like a fresh install?** The new code is pointing at a different or empty database. Check the credentials in [Configuration](Configuration).
- **Something else off?** Restore your backup, then see [FAQ and troubleshooting](FAQ-and-troubleshooting).
