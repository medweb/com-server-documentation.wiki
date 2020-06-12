pswatcher (process watcher) is a daemon that ensures specific other daemons are still running. This user-configured service is used to automatically restart a watched service that has crashed or is otherwise not running.

Currently, it watches for:
* php7.0-fpm
* mysqld
* nginx
* syncthing

Note: it will automatically restart any service you specifically tell to stop. If you need to do maintenance or need one of these watched services to remain turned off for testing purposes, you must first disable pswatcher or temporarily modify the pswatcher.conf file and restart pswatcher.

## Config file
```
[/etc/php/7.0/fpm/php-fpm.conf]
occurs = none
action = service php7.0-fpm restart

[/usr/sbin/mysqld]
occurs = none
action = service mysql restart

[/usr/sbin/nginx]
occurs = none
action = service nginx restart

[/usr/bin/syncthing]
occurs = none
action = systemctl restart syncthing@www-data.service
```