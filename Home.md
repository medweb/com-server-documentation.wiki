Welcome to the com-server-documentation wiki!

## Emergency documentation

If the site is down, rebooting vps1 is usually a good first step to take. Also, check [vps1.med.ucf.edu](https://vps1.med.ucf.edu) and [vps2.med.ucf.edu](https://vps2.med.ucf.edu) for [server status](https://github.com/medweb/com-server-documentation/wiki/VPS-Uptime-Utility-Check) to diagnose the problem.

* [Server status guide](https://github.com/medweb/com-server-documentation/wiki/VPS-Uptime-Utility-Check)

If the status page shows vps2 up but vps1 down for any services, the first step is to stop certain services on vps1 so the load balancer (net scaler) will fail over to vps2. Assuming vps2 is working, the website will be restored while you fix the problem on vps1.

* [How to transfer to vps2 and work on vps1](https://github.com/medweb/com-server-documentation/wiki/How-to-failover-to-vps2-and-work-on-vps1)

### Database fixes
Follow this guide to fix the database, in the event the service fails to start properly. If the site is showing a database connection problem, or if the debug site shows php is running but the mysql connection is failing, you may need to force the database cluster to reinitialize
* [Reinitialize database - mysql galera cluster startup](https://github.com/medweb/com-server-documentation/wiki/Reinitializing-the-database---mysql-galera-cluster-startup)
