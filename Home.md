Welcome to the com-server-documentation wiki!

## Logging in

If you're on a mac, run this command in your terminal:

<pre>ssh <b>username</b>@vps1.med.ucf.edu -p 32</pre>

On windows, get Putty and connect to vps1.med.ucf.edu and specify port 32.

Almost all the commands listed on this wiki require you to run them as root, so generally you'll switch to the root user after logging in.

`sudo -i`

## Rebooting

To reboot a server, there are two options. The recommended option is a standard reboot, which requires logging in and issuing a `reboot` command.

The other option is to login to [Media Temple's website](https://ac.mediatemple.net/login.mt), go to the server admin page for the server in question, and click the reboot button.

## Emergency documentation

If the site is down, rebooting vps1 is usually a good first step to take. Also, check [vps1.med.ucf.edu](https://vps1.med.ucf.edu) and [vps2.med.ucf.edu](https://vps2.med.ucf.edu) and [vps3.med.ucf.edu](https://vps3.med.ucf.edu) for [server status](https://github.com/medweb/com-server-documentation/wiki/VPS-Uptime-Utility-Check) to diagnose the problem.

* [Server status guide](https://github.com/medweb/com-server-documentation/wiki/VPS-Uptime-Utility-Check)

If the status page shows vps2 up but vps1 down for any services, the first step is to stop certain services on vps1 so the load balancer (net scaler) will fail over to vps2. Assuming vps2 is working, the website will be restored while you fix the problem on vps1.

* [How to transfer to vps2 and work on vps1](https://github.com/medweb/com-server-documentation/wiki/How-to-failover-to-vps2-and-work-on-vps1)

### Failover/tertiary server
In the event that both servers are down (that is, the nginx service is unavailable for both servers), the "load balancer"/"netscaler" service provided by IT will automatically point our 4 primary websites to their respective tertiary backup servers. These servers are hosted by COMIT, and the files and database entries are copied to them every night.

The only file that is unique to the tertiary server is the `wp-config.php` file. It is set up to point to the internal sql databases, and it also has a line of code added to prevent users from logging into the website. If you absolutely have to login to the failover servers, you must FTP to the server: `sftp://production.med.ucf.edu`. Modify the `wp-config.php` file, editing the line with `define('AUTH_KEY', ...`. Remove the `. rand()` piece and save the file. This will allow logins again, as the auth_key is normally randomized on each page load for the tertiary server.

### Database fixes
Follow this guide to fix the database, in the event the service fails to start properly. If the site is showing a database connection problem, or if the debug site shows php is running but the mysql connection is failing, you may need to force the database cluster to reinitialize
* [Reinitialize database - mysql galera cluster startup](https://github.com/medweb/com-server-documentation/wiki/Reinitializing-the-database---mysql-galera-cluster-startup)

### Disk space
If the server fails to boot, or if the database just won't start, it's possible the server is out of disk space. Follow this guide to check and resolve.
* [Disk space recovery](https://github.com/medweb/com-server-documentation/wiki/Disk-space)