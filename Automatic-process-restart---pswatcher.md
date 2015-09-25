pswatcher (process watcher) is a daemon that ensures specific other daemons are still running. This user-configured service is used to automatically restart a watched service that has crashed or is otherwise not running.

Currently, it watches for:
* php5-fpm
* hhvm
* mysql
* nginx

Note: it will automatically restart any service you specifically tell to stop. If you need to do maintenance or need one of these watched services to remain turned off for testing purposes, you must first disable pswatcher or temporarily modify the pswatcher.conf file and restart pswatcher.

## Config file
```
[hhvm]
occurs = none
action = service hhvm restart

[php-fpm]
occurs = none
action = service php5-fpm restart

[nginx]
occurs = none
action = service nginx restart

[mysql]
occurs = none
action = service mysql restart
```