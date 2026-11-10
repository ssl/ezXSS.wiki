# Upgrading from ezXSS 4.x

ezXSS 5.0 is a full rewrite, but it reads your existing 4.x database directly. You point the new code at the same database, open the panel, and run a one-time upgrade. Your accounts, payloads, reports and sessions carry over.

Installing for the first time instead? See [Installation](Installation).

## 1. Back up first

The upgrade rewrites your tables in place and there is no downgrade, so back up the database and files before you start:

```bash
mysqldump --single-transaction --routines -u ezxss_user -p ezxss_db > ezxss-4x-backup.sql
tar czf ezxss-4x-files.tar.gz /path/to/your/ezxss
```

## 2. Run the upgrade

1. **Deploy the 5.0 code** over your old install, keeping the same database host, name, user and password so the new code connects to the same database (see [Configuration](Configuration)).
2. **Open `/manage` in a browser.** ezXSS detects the old 4.x database and offers the upgrade instead of a fresh install.
3. **Start the upgrade** and wait for it to finish.
4. **Log in** with your existing username and password. Two-factor carries over too.

The upgrade is safe to re-run: if it is interrupted, just start it again. It won't touch a database that is already on 5.0.

## 3. What's different

Most of this is invisible once you log in, but a few things change:

- **New panel and API.** The panel is now a single-page app at `/manage` with token-based login (see [API](API)).
- **Roles instead of ranks.** Users are now `admin` or `user`, with optional per-user permissions. Accounts that were disabled in 4.x come back **banned** (login blocked) - unban them from [Users and permissions](Users-and-permissions).
- **No more "Fallback (default)" payload.** Requests that match no payload are now grouped automatically under a catch-all, so the old fallback row is removed. Nothing in your history is lost (see [Reports](Reports)).
- **Old share links stop working.** Shares are stored differently now; recreate any you still need from the report view.

## 4. Check it worked

- Log in and confirm your account and role look right.
- Open a few [Payloads](Payloads) - extra pages, filters and collect toggles should be intact.
- Spot-check some older [Reports](Reports) and, if you use persistent mode, a few [Sessions](Sessions-and-persistent-mode).
- Re-test the [Alerts](Alerts) channels you use.

## Trouble?

- **Upgrade stopped partway?** Start it again - completed steps are skipped.
- **Panel acts like a fresh install?** The new code is pointing at a different or empty database. Check the credentials in [Configuration](Configuration).
- **Something else off?** Restore your backup, then see [FAQ and troubleshooting](FAQ-and-troubleshooting).
