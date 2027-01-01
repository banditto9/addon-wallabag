# _wallabag_ app (add-on) for Home Assistant

_wallabag_ app (earlier 'add-on') for Home Assistant (HA) - a web application allowing you to save web pages for later reading. Similar to Instapaper, ReadLater self-hosted functionality. Click, save and read it when you want.

![_wallabag_ screenshot](images//screenshot.png)

- Further information can be found at https://wallabag.org
- Install details: https://github.com/banditto9/addon-wallabag/blob/main/wallabag/DOCS.md

**Please note that Home Assistant always installs whatever is on the main branch. "Releases" are for a history of tagged, known-working states.**

##
**(!)For clean installations - onetime DB manual steps required:**

This app/add-on uses MariaDB (MySQL) for storing data (MariaDB and phpmyadmin apps/add-ons should be installed to run this app/add-on accordingly)

1) MariaDB requires manual user creation (with some password) - easy to do via 'phpmyadmin' separate app (add-on). Earlier automated DB setup under 'service' account doesn't work anymore, freshly installed app/add-on simply can't be started without connection to DB.
2) Then create _wallabag_ db in phpmyadmin (database_charset: utf8mb4 for emoji support and more wider charset support during import)
3) Add priviliges for the created user to the _wallabag_ DB.
4) Connect to the created _wallabag_ DB with the created user as a 'remote connection'.

**Some tips & notes:**
- SSL cert (if exposed to the Internet) is easier to handle via NGINX Proxy Manager (NPM).
- I have exposed the app and my settings are as follows below, SSL forced https is managed by NPM (&port forward on router) so SSL is false here.
- Deletion of _wallabag_ app/add-on doesn't touch the DB data. You can reinstall the app/add-on and use the existing _wallabag_ db later if required.
- Once you have migrated to _wallabag_ 2.6.x you won't be able to access DB with earlier versions of _wallabag_ (2.5.x) due to the different scheme of DB (migration will be performed by newer version). Please do DB backups first (easy via myphpadmin app/add-on) if you have to switch between different versions of _wallabag_.
- If you delete MariaDB app (add-on) you will loose _wallabag_ data.
- "noisy log" filter (/usr/local/sbin/[quiet-nginx-logs.sh](https://github.com/banditto9/addon-wallabag/blob/main/wallabag/rootfs/usr/local/sbin/quiet-nginx-logs.sh)) for NGINX - authorized logins, mobile app polling like /api/version should vanish from the log, while real failures such as 401, 404 and 500 stay visible. This reduces huge amount of noisy output in the add-on/app output in HA.
- NGINX proxy manager (if used): better to switch off cache option and restart it as sometimes proper html/css may be displayed incorrectly at first launch.
- When using official mobile _wallabag_ app on Android it's recommended to keep outside (port forward for home self-hosted) not only port 443 but 80 as well with strict redirection from 80 to 443 as mobile app first always tries connecting port 80 (seems to be hardcoded or something like that - at least for v2.6.0) and having only 443 will make it fail to connect. Mobile app also lacks 2FA authentication support. Once the Android app is authenticated, you can put forced redirect to 443 (next time you will re-authenticate Android app from the scratch, opening port 80 may be highly likely required again) - better to ask _wallabag_ developer team about this behaviour.
```
ssl: false
certfile: fullchain.pem
keyfile: privkey.pem
twofactor_auth: false
anyone_can_register: false
locale: en
fosuser_confirmation: true
app_url: https://wallabag.example.com
remote_mysql_host: core-mariadb
remote_mysql_database: wallabag
remote_mysql_username: wallabag
remote_mysql_password: changemenow
remote_mysql_port: 3306
```

**NGINX Proxy Manager settings for both local (http) and external (https) connections:**

When you plan to use the _wallabag_ both with http/https the following settings may be required due to the CORS issue as wallbag uses one specified URL which is usually https. By doing settings similar to the following ones may help you to overcome CORS issue and use _wallabag_ both locally and externally.

<details>

<summary>📷 Click to show screenshots</summary>

![_wallabag_ COSR issue1](images/CORS_fonts_issue1.png)
![_wallabag_ COSR issue2](images/CORS_fonts_issue2.png)

</details>

## Environment versions:
- _wallabag_: [2.6.19](https://wallabag.org/news/20261124-new-release-wallabag-2619/)
- Base image 9.7.0 (Debian 13 trixie)
- PHP 8.4.27 as min ver (PHP2shell breach)
- Node.js 2x

## Authors & credits:
- Copyright © 2013-current [Nicolas Lœuillet](mailto:nicolas@loeuillet.org)
- [MIT License](https://en.wikipedia.org/wiki/MIT_License). See the [COPYING.md](https://github.com/wallabag/wallabag/blob/master/COPYING.md) file for more details.
- The original setup of this Home Assistant app (add-on) was done by [Paulo Costa](https://github.com/coostax/addon-wallabag)
- _wallabag_ [official repo](https://github.com/wallabag/wallabag)
