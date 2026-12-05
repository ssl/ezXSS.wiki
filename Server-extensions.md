# Server extensions

Server extensions are small PHP files that load at the start of every request, before routing, so they can add behaviour to ezXSS without touching core. They register **hooks** on events core fires (ingest, alerts, routing, auth, payload build) and can add their own routes and database tables.

> This is the server-side extension system. For the **client-side JavaScript** modules that get merged into the served payload, see [Extensions](Extensions).

## Where they live

Drop files into the `extensions/` folder in the install root:

- `extensions/name.php` is loaded directly.
- `extensions/name/extension.php` is loaded - use a folder when you ship extra files (SQL, assets, helper classes).

Dotfiles are skipped. An extension is local to one install: the `extensions/` folder is intentionally empty in git and everything you add is ignored. A fatal error in one extension is logged and does not take the site down.

## Registering a hook

Register listeners with `Hook::listen($event, $callback, $priority)`. Core dispatches an event in one of three ways:

- `Hook::fire($event, ...$args)` - runs an action for its side effects only.
- `Hook::filter($event, $value, ...$ctx)` - threads a value through every listener; each returns the new value.
- `Hook::until($event, ...$args)` - stops at the first listener that returns a non-null value (middleware / override).

## Hooks fired by core

| Event | Type | Where | Use for |
|-------|------|-------|---------|
| `request.before` | fire | start of every public + api request | IP/abuse blockers, CAPTCHA gate, maintenance |
| `route.public` | until | public router, before the payload is served | custom public pages (return true if handled) |
| `route.api` | until | api router, before the 404 | custom `/api/...` endpoints (return true if handled) |
| `auth.signup` | filter | registration | validate/transform signup (CAPTCHA, email); throw to reject |
| `auth.login` | fire | after a successful login | per-role side effects, welcome back |
| `user.created` | fire | after a user is created | assign a role, send credentials |
| `payload.before_create` | fire | before a payload is created | enforce a quota (throw to block) |
| `payload.assembled` | filter | payload build, after assembly | edit the served payload (prepend a header banner, inject code) |
| `report.before_store` | filter | callback ingest, before store | enrich (geo), or return null to drop |
| `report.stored` | fire | after a report is stored | post-store side effects |
| `report.view` | filter | single report fetch | mask fields by role (data retention) |
| `alert.report` | fire | alert dispatch | observe a report before alerts go out |
| `alert.mail` | until | mail alert transport | route mail through an external service (return true to skip the default) |
| `migrate` | fire | migrator run (`$db` arg) | create your own tables |
| `alerts.save` | fire | alert settings saved (`$userId`, `$body`) | react to alert configuration changes |
| `auth.username_rule` | filter | signup form and install | change the username label, pattern and hint |
| `error.message` | filter | any error response (`$message`, `$status`) | rewrite the message shown to clients |
| `payload.validate` | fire | payload identifier check (`$identifier`, `$user`) | add your own rules (throw to reject) |
| `payload.config` | filter | payload config served to the payload (`$config`, `$row`) | adjust the served config per payload |
| `payload.collect` | filter | collect toggles on payload update (`$requested`, `$user`) | limit what a user may collect |

## Roles and capabilities

Roles and capabilities are native (see [Users and permissions](Users-and-permissions)). Make a role in the panel and tick the capabilities it needs; an extension reads `$user['role']` for numeric tiers (quota, retention) that a boolean capability cannot express.

## Config and secrets

Read config and secrets from `.env` via `Config::get('MY_KEY')` - never hardcode keys. Scripts added through `panel.scripts` are served in the public panel bundle, so keep secrets server-side (in your `extension.php`), never in client JS.

## Example

A tiny extension that attaches Cloudflare geo data to every incoming report:

```php
<?php
// extensions/geo.php - add Cloudflare geo to each report's meta
Hook::listen('report.before_store', function ($data) {
    if (!empty($_SERVER['HTTP_CF_IPCOUNTRY'])) {
        $data->ez_geo = array(
            'country' => $_SERVER['HTTP_CF_IPCOUNTRY'],
            'city'    => $_SERVER['HTTP_CF_IPCITY'] ?? '',
        );
    }
    return $data;
});
```

And one that prepends a banner to every served payload, using the `payload.assembled` filter:

```php
<?php
// extensions/banner.php - prepend a header comment to the served payload
Hook::listen('payload.assembled', function ($content, $config) {
    return "/* Authorized security testing only. */\n" . $content;
});
```
