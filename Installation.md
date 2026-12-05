# Installation

Install ezXSS 5.0 from scratch, with Docker or by hand on Apache or NGINX. It's plain PHP - no Composer, no libraries, no build step - so you upload the files and go.

Moving an existing install to 5.0? Read [Upgrading](Upgrading) instead.

## What you need

- **PHP 7.1+** (through PHP 8) with the **PDO MySQL** extension (`pdo_mysql`).
- A **MySQL or MariaDB** database and a user that can create tables. ezXSS makes its own tables on first run.
- A **domain name**. Payloads are referenced by it, so a short domain keeps injected snippets small (see [shortboost](https://github.com/ssl/shortboost)). It only has to resolve for the browsers you test.
- An **SSL certificate**. A browser on an `https://` page refuses scripts from plain `http://`, so you almost always want TLS. [Cloudflare](https://www.cloudflare.com/) and [Let's Encrypt](https://letsencrypt.org/) offer it free.

---

## Option 1 - Docker

The repo ships a Compose stack with its own database. From the repo root:

```bash
docker compose up --build
```

This runs with zero config: a MySQL database and a PHP 8 + Apache container on ports **80** and **443**, with a self-signed cert so HTTPS works out of the box. Nothing is installed until you open the site and complete the first-run screen.

For a real deployment, set your own values first by copying the template to `.env` in the repo root (next to `docker-compose.yml`):

```bash
cp .env.example .env
```

```ini
# Database credentials (shared by the db and app services).
DB_NAME=ezxss
DB_USER=ezxss
DB_PASS=change-me-strong-password

# Public hostname of the instance (used for panel allow-list, CORS + optional certbot).
DOMAIN=localhost
TIMEZONE=UTC
DEBUG=false

# Host port mappings.
HTTP_PORT=80
HTTPS_PORT=443

# Reverse proxy - set true when behind Cloudflare / nginx / a load balancer
# so reports record the real client IP instead of the proxy's.
TRUST_PROXY=false

# Attempt a Let's Encrypt certificate on boot (needs a real, publicly
# resolvable DOMAIN with ports 80/443 reachable).
INSTALL_CERTIFICATE=false
```

- Set `INSTALL_CERTIFICATE=true` with a real, publicly resolvable `DOMAIN` and open ports 80/443 to get a free Let's Encrypt cert on boot. Otherwise the self-signed one is used.
- Set `TRUST_PROXY=true` when running behind a reverse proxy (Cloudflare, nginx) so report IP addresses reflect the real client. See [Configuration](Configuration).
- Mail alerts are configured in the panel under [Alerts](Alerts), not in the image.
- Screenshots and issued certs persist across rebuilds via named volumes.

---

## Option 2 - Manual install on Apache

**1. Put the files in your web root** (for example `/var/www/html`) and point your virtual host at it.

```bash
git clone https://github.com/ssl/ezXSS.git
```

**2. Enable the shipped `.htaccess`.** It routes all requests through `init.php`, forwards the `Authorization` header so API tokens work, and keeps static assets reachable. Your site needs `mod_rewrite`, `mod_headers`, and override allowed:

```apache
<Directory /var/www/html>
    Options -Indexes +FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
```

```bash
a2enmod rewrite headers
systemctl restart apache2
```

With routing active, sensitive paths such as `.env`, `init.php`, `core/`, `models/`, and `api/` can't be read over HTTP.

**3. Create your config.** Copy the template and fill in your database details (see the [.env reference](#env-reference)):

```bash
cp .env.example .env
```

**4. Open the site and create the first admin.** Create an empty database matching `DB_NAME`, then open your domain. With no admin yet, you get the first-run install screen.

![The ezXSS first-run install screen](images/install.png)

Enter a username and password for the first administrator and submit:

- **Username:** letters and digits only, 2 to 60 characters.
- **Password:** at least 12 characters.

ezXSS applies its schema, seeds defaults, creates your admin, and drops you at the login page.

![The ezXSS login screen after a successful install](images/login.png)

---

## Option 3 - Manual install on NGINX

NGINX doesn't read `.htaccess`, so reproduce the routing in your server block. The repo ships a complete reference at `nginx-rewrite.conf`; the core of it:

```nginx
server {
    listen 443 ssl;
    server_name your-domain.example;
    root /var/www/html;

    index index.html;
    client_max_body_size 150m;

    location ^~ /assets/ {
        try_files $uri =404;
        expires 1h;
    }

    location ^~ /.well-known/acme-challenge/ {
        try_files $uri =404;
    }

    location ~ /\.(?!well-known) {
        deny all;
        return 404;
    }

    location / {
        rewrite ^ /init.php last;
    }

    location = /init.php {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php-fpm.sock;   # adjust to your PHP-FPM socket
        fastcgi_param SCRIPT_FILENAME $document_root/init.php;
        fastcgi_param HTTP_AUTHORIZATION $http_authorization;
    }
}
```

The `.env` file and first-run step are the same as Apache above.

> Reports can carry large page captures (full DOM and optional screenshots). If large reports fail to save, raise PHP's `post_max_size` and `memory_limit`. The Docker image and reference NGINX config use a 150M body limit.

---

## `.env` reference

At minimum, set your database connection and public domain. Every key has a default, so you only set what you change. The defaults below are the code defaults; with Docker, `DB_NAME`, `DB_USER` and `DB_PASS` default to `ezxss` (set in `docker-compose.yml`) instead of `root`.

```ini
# Application
VERSION=5.0
DEBUG=false
DOMAIN=localhost
TIMEZONE=UTC

# Database (MySQL / MariaDB)
DB_HOST=localhost
DB_PORT=3306
DB_NAME=ezxss
DB_USER=root
DB_PASS=
DB_CHARSET=utf8mb4

# Access control
IP_LOCK=false
ALLOWED_IPS=

# Authentication
SESSION_TTL=604800         # panel token lifetime in seconds (7 days)
PANEL_DOMAINS=             # extra hosts allowed to serve the panel
PANEL_PATH=manage          # URL segment the panel is served under (default manage)

# Reverse proxy
TRUST_PROXY=false          # trust CF-Connecting-IP / X-Forwarded-For

# Docker only
HTTP_PORT=80
HTTPS_PORT=443
INSTALL_CERTIFICATE=false
```

The real `.env` is gitignored, so secrets stay out of version control. [Configuration](Configuration) documents every key (access control, session lifetime, panel allow-list, reverse proxy) and every in-app setting.

---

## Two defaults worth knowing

Both ship off and are managed later from the dashboard:

- **Kill switch** - a single global off-switch that takes the whole instance dark, to instantly stop an active test. Once a password is set, re-enable access by visiting the site with `?pass=<your-password>` appended.
- **Self-registration** - new installs don't allow open sign-up. The first admin creates further users; you can turn this on later in settings.

---

## If something's off

- **Install screen reappears.** The app probably can't reach the database. Re-check `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS`.
- **Blank page or raw error.** Set `DEBUG=true` to see the PHP error, fix it, then set it back.
- **Payloads load on `http://` but not `https://`.** Mixed-content rule - your instance needs a valid SSL certificate.
- **Panel loads but source files are downloadable.** Requests aren't routing through `init.php`. On Apache, check `mod_rewrite` and `AllowOverride All`; on NGINX, the `rewrite ^ /init.php` rule and the dotfile `deny` block.

For more, see [FAQ and troubleshooting](FAQ-and-troubleshooting).

> **Use responsibly.** ezXSS is for authorized security testing. Only place payloads on systems you own or have explicit written permission to test.
