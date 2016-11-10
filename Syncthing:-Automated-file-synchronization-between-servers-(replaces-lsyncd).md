Syncthing is a file sync service that automatically scans and syncs directoryes between connected devices.

This was installed to replace `lsyncd`. Since our servers are virtual servers running on OpenVZ, we are at the hosting providers mercy with regards to kernel options. One such option, the `inotify` limit, is set to a default of 8192. This means that up to 8192 files can be monitored via lsyncd and other file monitoring services.

Since our web directory has grown beyond that file count, and since Media Temple is unable or unwilling to increase the limit, we must use a sync service that does not rely on inotify events to run a sync. While it is somewhat less efficient and less instant, Syncthing is able to run scans every minute and sync only files that have changed.

## Installation
Syncthing is not included in the default Ubuntu repositories, so we must add the specific syncthing repository to our list. Follow the instructions on the syncthing website to [add the repository channel](http://apt.syncthing.net/).

After installing, an nginx server config must be created for the service in order to access the GUI config. While syncthing can be set up via command line, it is not a simple task. The GUI can be enabled and disabled merely by adding and removing the nginx symlink from the `servers-enabled` folder. For production use, it is recommended to remove the config to prevent another possible avenue of attack.

Since there is no `sync.med.ucf.edu` domain, we'll use `staging.med.ucf.edu`. That domain is not currently being used, and there is https available.

### Nginx config
```
server {
	listen 80;
	server_name staging.med.ucf.edu;
	return 301 https://$server_name$request_uri;
}

server {
	listen 443 ssl;
	server_name staging.med.ucf.edu;

	ssl on;
	ssl_certificate /etc/ssl/certs/med_ucf_edu.chained.crt;
	ssl_certificate_key /etc/ssl/private/med_ucf_edu.2015.key;

	access_log /var/log/nginx/sync_staging.med.ucf.edu.access.log;
	error_log /var/log/nginx/sync_staging.med.ucf.edu.error.log;

	root /var/www/.config/syncthing;

	location /vps1/ {
		proxy_set_header        Host $host;
		proxy_set_header        X-Real-IP $remote_addr;
		proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header        X-Forwarded-Proto $scheme;

		proxy_pass              http://vps1.med.ucf.edu:8384/;
	}
	location /vps2/ {
		proxy_set_header        Host $host;
		proxy_set_header        X-Real-IP $remote_addr;
		proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header        X-Forwarded-Proto $scheme;

		proxy_pass              http://vps2.med.ucf.edu:8384/;
	}
	location /vps3/ {
		proxy_set_header        Host $host;
		proxy_set_header        X-Real-IP $remote_addr;
		proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header        X-Forwarded-Proto $scheme;

		proxy_pass              http://vps3.med.ucf.edu:8384/;
	}
}
```

### Init script
Syncthing doesn't come with an init script, so copy this into `/etc/init.d/syncthing`.

```
#!/bin/sh
### BEGIN INIT INFO
# Provides: syncthing
# Required-Start: $local_fs $remote_fs
# Required-Stop: $local_fs $remote_fs
# Should-Start: $network
# Should-Stop: $network
# Default-Start: 2 3 4 5
# Default-Stop: 0 1 6
# Short-Description: Multi-user daemonized version of syncthing.
# Description: Starts the syncthing daemon for all registered users.
### END INIT INFO

# Replace with users you want to run syncthing clients for
syncthing_USERS="www-data"
DAEMON=/usr/bin/syncthing

startd() {
  for stuser in $syncthing_USERS; do
    HOMEDIR=$(getent passwd $stuser | awk -F: '{print $6}')
    if [ -f $config ]; then
      echo "Starting syncthing for $stuser"
      start-stop-daemon -b -o -c $stuser -S -u $stuser -x $DAEMON
    else
      echo "Couldn't start syncthing for $stuser (no $config found)"
    fi
  done
}

stopd() {
  for stuser in $syncthing_USERS; do
    dbpid=$(pgrep -fu $stuser $DAEMON)
    if [ ! -z "$dbpid" ]; then
      echo "Stopping syncthing for $stuser"
      start-stop-daemon -o -c $stuser -K -u $stuser -x $DAEMON
    fi
  done
}

status() {
  for stuser in $syncthing_USERS; do
    dbpid=$(pgrep -fu $stuser $DAEMON)
    if [ -z "$dbpid" ]; then
      echo "syncthing for USER $stuser: not running."
    else
      echo "syncthing for USER $stuser: running (pid $dbpid)"
    fi
  done
}

case "$1" in
  start) startd
    ;;
  stop) stopd
    ;;
  restart|reload|force-reload) stopd && startd
    ;;
  status) status
    ;;
  *) echo "Usage: /etc/init.d/syncthing {start|stop|reload|force-reload|restart|status}"
     exit 1
   ;;
esac

exit 0
```

Next, make sure the script is executable. `chmod +x /etc/init.d/syncthing`.

Add the init script to the startup queue. `update-rc.d syncthing defaults`

## First run setup
Create a `.config` folder for www-data. `mkdir /var/www/.config && chown www-data. /var/www/.config`

Start syncthing. `service syncthing start`. Stop it again, since we need to modify the generated config. `service syncthing stop`.

Edit the config file to allow non-localhost access to the web GUI. `nano /var/www/.config/syncthing/config.xml`.
* Change this line: `<address>*127.0.0.1*:8384</address>`
* to this line: `<address>*0.0.0.0*:8384</address>`

Start syncthing again. `service syncthing start`.

### Index.html
Create an index.html file to allow easy access to the other sync settings. `nano /var/www/.config/syncthing/index.html`

```
<html>
<body>
<div><a href="/vps1/">VPS1 Sync Settings</a></div>
<div><a href="/vps2/">VPS2 Sync Settings</a></div>
<div><a href="/vps3/">VPS3 Sync Settings</a></div>
</body>
</html>
```

### Firewall setup
Add a rule to allow communication between the servers on port 8384 in order to allow proxying the GUI. `nano /etc/iptables/rules.v4`

```
-A INPUT -p tcp -m tcp --dport 8384 --source 72.10.32.240/32 -j ACCEPT

-A INPUT -p tcp -m tcp --dport 8384 --source 72.47.239.135/32 -j ACCEPT

-A INPUT -p tcp -m tcp --dport 8384 --source 70.32.91.250/32 -j ACCEPT
```
### Web GUI setup
Go to [staging.med.ucf.edu](https://staging.med.ucf.edu). Click on the server you want to configure.

Set the username and password to be the same as our staging database (`com_stg_app` and its password).

Remove the default folder it wants to sync.

### Connecting servers
After following the setup instructions on each server, you must link the servers so that they can be authorized to sync with one another.

Go to Actions->Show ID and copy the long text string. In the other server, add a remote server and paste in the string. Do the same on vps3 until all 3 servers list the other two.

Finally, add all the individual web folders (such as `/var/www/med.ucf.edu/production`) on vps1, and share the production folders with vps2.