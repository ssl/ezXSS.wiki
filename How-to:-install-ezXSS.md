ezXSS is ez to install. You have multiple options to install ezXSS, either on a already running webserver with Apache / NGINX, or with Docker.

Before installing, make sure you have a few things:
* Server or hosting with PHP 7.1 or up
* Domain name (consider a short one)
* SSL Certificate to test on https websites (consider Cloudflare or Let's Encrypt for a free SSL)

It's best to already have your domain pointed to the web root where you gonna install ezXSS, and a certificate is already present. 

## Install with Apache
* Clone/download the repository and put the files in the document root (e.g. /var/www/html/)
* Rename `.env.example` to `.env`
* Create an empty database and provide your database information in `.env`
* Visit **/manage/install** in your browser and setup your account
* Done! That was ez right?

If you have any problems with the panel not showing up make sure you have headers, rewrite and curl modules enabled
* `a2enmod rewrite headers`
* `apt-get install curl php-curl`

Also check that `.htaccess` is also uploaded in your webroot, and `AllowOverride All` is present in your Apache config, most cases somewhere in `/etc/apache2/apache2.conf`.

## Installing ezXSS with Docker
Utilize Docker for an easy installation of ezXSS, inclusive of an automatically configured LetsEncrypt certificate. For Docker installation instructions, refer to the Docker Documentation: https://docs.docker.com/engine/install/.

### 1. Clone the Repository
Begin by cloning the ezXSS repository and navigating into the directory:

```bash
git clone https://github.com/ssl/ezXSS
cd ezXSS
```

### 2. Configure the environment
The configuration file can be edited to your liking and needs some small edits to work for you.

- Copy the example environment file to create your own .env configuration file:
```bash
cp .env.example .env
```
- Edit the `.env` file using your preferred text editor (e.g., vim, nano). With Docker, modify the following essential settings:
```
dbPassword=changeme # Assign a securely generated password
autoInstallCertificate=true # Enables automatic certificate generation and installation
domain=example.ezxss.com # Designate the serving domain for ezXSS and corresponding certificate
```
- To operate ezXSS locally without SSL, adjust the following option:
```
httpmode=true # Activates ezXSS in non-SSL mode
```
- For email notifications, configure SMTP details in the `msmtprc` file. To disable mail alerts:
```
useMailAlerts=false # Disables email alert setup
```

### 3. Launch the Docker Container
Initiate the ezXSS container with Docker Compose:
```bash
docker compose up -d
```

After Docker is done, ezXSS will be accessible within a minute. For troubleshooting, inspect the container logs:
```bash
docker ps
docker logs <container id of ezxss>
```

### 4. Complete the Installation
Finalize the setup by:
- Navigating to **/manage/install** in your web browser.
- Completing the installation with the creation of an admin account, specifying a username and password.


## Install with nginx
* Clone the repository and put the files in the document root
* Setup your config (e.g. /etc/nginx/sites-enabled/default) like the example: [nginx-rewrite.conf](https://github.com/ssl/ezXSS/blob/master/nginx-rewrite.conf)
* Rename `.env.example` to `.env`
* Create an empty database and provide your database information in `.env`
* Visit **/manage/install** in your browser and setup your account
* Done! That was ez right?