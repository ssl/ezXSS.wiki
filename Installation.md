ezXSS is ez to install

- Clone the repository and put the files in the document root
- Rename config.ini.example to config.ini
- Create an empty database and provide your database information in config.ini
- Visit /manage/install in your browser and setup a password and email
- Done! That was ez right?

Make sure you have Apache with headers, rewrite and curl modules enabled (with a2enmod, apt-get curl+php-curl) and that .htaccess file is correctly uploaded and allowed in vhost config (AllowOverride All).