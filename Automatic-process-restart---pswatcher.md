pswatcher (process watcher) is a daemon that ensures specific other daemons are still running. This user-configured service is used to automatically restart a watched service that has crashed or is otherwise not running.

Currently, it watches for:
* php8.1-fpm
* mariadb
* nginx
* syncthing

Note: it will automatically restart any service you specifically tell to stop. If you need to do maintenance or need one of these watched services to remain turned off for testing purposes, you must first disable pswatcher or temporarily modify the pswatcher.conf file and restart pswatcher.

## Config file
```
[/etc/php/8.1/fpm/php-fpm.conf]
occurs = none
action = systemctl restart php8.1-fpm

[/usr/sbin/mysqld]
occurs = none
action = systemctl restart mariadb

[/usr/sbin/nginx]
occurs = none
action = systemctl restart nginx

[/usr/bin/syncthing]
occurs = none
action = systemctl restart syncthing@www-data.service
```