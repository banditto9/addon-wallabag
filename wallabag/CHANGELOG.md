**v1.4.0 ~ v1.4.2**
- base image 9.7.0
- _wallabag_ 2.6.18  (read more in the [official blog](https://wallabag.org/news/20261119-new-release-wallabag-2618/))
- base image 9.6.0

**v1.3.0**
- _wallabag_ 2.6.17

**v1.2.0**
- _wallabag_ 2.6.16

**v1.1.0 ~ v1.1.1**
- v1.1.1 - base image 9.5.2
- _wallabag_ 2.6.15 (read more in the [official blog](https://wallabag.org/news/20261028-new-release-wallabag-2615/))
- "noisy log" filter for NGINX - authorized logins, mobile app polling like /api/version should vanish from the log, while real failures such as 401, 404 and 500 stay visible. This reduces huge amount of noisy output in the add-on/app output in HA.

**v1.0.1 ~ v1.0.8**
- v1.0.8 - base image 9.5.1
- v1.0.7 - PHP2shell hardening (PHP min ver 8.4.27 check, if not build fails)
- v1.0.6 - base image 9.5.0 (Debian 13 trixie)
- v1.0.5 - change from php8.3 to 8.4
- v1.0.4 - parameters.yml - small tidy up, added commented (unused in 2.6.x) parameter 'user_agent' as minor first step preparation for 2.7
- v1.0.3 - database_charset changed to utf8mb4 as per wallabag docs (emoji etc)
- v1.0.2 - increase max_execution_time value to 300s (5 minutes) for large imports and slow machines (default value of 30s caused issues importing more than 500 articles at once)
- v1.0.1 - corrected import (tested with Intapaper csv), previously it gave /uploads folder permission error

**v1.0**
- _wallabag_ 2.6.14
- Debian 13 (trixie) base image 9.4.0
- Environment software versions added to the log output for troubleshooting if any required
- (!)NB: For clean installations: MariaDB requires manual user creation (with some password), 'wallabag' db creation and addition of created user priviliges to the 'wallabag' DB, then use wallabag app/add-on as a remote connection
