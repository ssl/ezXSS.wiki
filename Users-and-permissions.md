# Users and permissions

ezXSS 5.0 is multi-user. Every account has a role that decides what it can do, an admin can tweak that per account, and you can share individual payloads and reports with specific teammates.

## Roles

- **admin** - full control. Sees and manages every payload, report, session and user.
- **user** - the default for new and self-registered accounts. Can create and delete its own payloads, view and share reports, interact with sessions on its payloads, and manage its own API keys. It can't touch other accounts, instance settings, or payloads it doesn't own.
- **custom roles** - make your own with whatever mix of permissions you want.

The full capability set:

| Capability | What it controls |
| --- | --- |
| `payload.create` | Create payloads |
| `payload.delete` | Delete payloads |
| `payload.share` | Share payloads with other users |
| `payload.viewall` | View all payloads, not just your own |
| `payload.behaviour` | Use advanced payload behaviours (parent toggle) |
| `payload.behaviour.persistent` | Enable persistent mode on a payload |
| `payload.behaviour.spider` | Enable the page spider |
| `payload.behaviour.beacon` | Enable CSP-bypass beacons |
| `payload.behaviour.customjs` | Use custom JavaScript in a payload |
| `payload.behaviour.pages` | Add extract-extra-pages |
| `payload.behaviour.filters` | Add allow/deny domain filters |
| `payload.behaviour.extensions` | Attach extensions to a payload |
| `report.view` | View reports |
| `report.viewall` | View all reports, not just your own |
| `report.share` | Create public share links for reports |
| `session.view` | View sessions |
| `session.viewall` | View all sessions, not just your own |
| `session.interact` | Queue console commands, start proxy, kill sessions |
| `user.manage` | Manage users and roles |
| `user.roles` | Create and edit custom roles |
| `settings.manage` | Change instance settings and extensions |
| `apikey.manage` | Create and revoke own API keys |
| `log.view` | View the audit log |

What a payload can actually do (persistent mode, spider, beacons, custom JS, extra pages, filters, extensions) also depends on the instance-wide switches under Settings -> Payload defaults. A user needs both the permission and the global switch on. See [Configuration](Configuration).

## Managing users

Open the **Users** screen (admins have it). It's a searchable table of every account with its role, access, 2FA status and creation date.

![](images/users.png)

- **Add a user.** Click **Add user**, set a username and password, pick a role. You can flip individual permission checkboxes to override the role's defaults.
- **Edit a user.** Open an account to change its role, reset the password, toggle permissions, or ban / delete it. Changes save instantly. You can't change your own role - change your own password on the Account screen.
- **Ban a user.** A reversible lockout. The account keeps its data but can't sign in, its [alerts](Alerts) go quiet, and its sessions and API keys are dropped. You can't ban yourself or the last admin.
- **Delete a user.** Permanent. Its payloads are reassigned to you so nothing is orphaned. You can't delete yourself or the last admin.

An account whose permissions differ from its role shows a **Custom** access tag, otherwise **Default**.

![](images/permissions.png)

## Managing roles

Click **Roles** on the Users screen. The admin role is locked. The base `user` role can be edited but not deleted. Custom roles can be edited and deleted - deleting one moves its users back to `user`. Editing a role uses the same permission editor as users, and auto-saves.

## Sharing payloads and reports

Need to give a teammate one engagement's data without making them an admin? Share the single payload or report instead of handing out a role. Only the owner or an admin can change sharing.

- **view** lets them see it; **edit** lets them see and change it.
- A report can also be shared with every account on the instance. Payloads can't.

Reports additionally have a public read-only **share link** (`/s/{slug}`) that exposes only the columns you pick, can mask the IP and can expire - see [Reports](Reports).

## API keys

An API key is a bearer token for calling the ezXSS API from outside the panel. Manage your own on the **Account** screen.

![The Account screen with API keys and alert destinations](images/account.png)

- **Create.** Click **Create key**, name it, and pick when it expires (Never, 30 days, or 1 year). The token is shown once - copy it then.
- **Use.** Send it as `Authorization: Bearer <token>`. It carries the permissions of the account that made it.
- **Revoke.** Click **Revoke** and the client stops working immediately. Keys also die when the account is banned or deleted.

See the [API](API) page for the full reference.

## GitHub avatar

Each account can set a **GitHub username** on the **Account** screen, under Profile. When set, the panel shows that user's public GitHub avatar in the topbar and anywhere the account appears. Leave it blank to show initials instead.

## Notepad

The **Account** menu includes a **Notepad** - a private per-account scratchpad (up to 50 000 characters) for notes, payload snippets, or anything you want to keep handy during a test. It auto-saves and is accessible through the [API](API) as well (`GET/POST /api/account/notepad`).

## Two-factor authentication (2FA)

ezXSS uses TOTP (6-digit codes, any authenticator app works). Set it up per account on the **Account** screen.

- **Enable.** Click **Enable two-factor**, scan the QR code (or enter the secret), then enter the current code to confirm. It only turns on after a valid code, so a mistyped secret can't lock you out.
- **Sign in.** Username and password, then the current 6-digit code.
- **Disable.** Enter a current code (or the account password) on the Account screen.

> There's no self-service recovery. If you lose your authenticator, an admin resets your account from the Users screen. Keep a backup of the TOTP secret when you enable it.
