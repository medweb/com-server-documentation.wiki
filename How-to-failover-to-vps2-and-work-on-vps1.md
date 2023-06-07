## Purpose
VPS1 is our primary server, with VPS2 being the failover (VPS3 is needed for database Galera clusters, but it does not host any files). If any work needs to be done on VPS1, you should disable `nginx`, which will force the load balancer to detect vps1 as down and fail over to vps2.

If you have already tried rebooting the server, or if you need to work on the server prior to rebooting, you'll need to disable the automatic process watcher first.

## Steps
1. Login to vps1 via ssh
* `ssh vps1.med.ucf.udu -P 32`
2. Switch to root
* `sudo -i`
3. Disable the [automatic process watcher](https://github.com/medweb/com-server-documentation/wiki/Automatic-process-restart---pswatcher)
* `systemctl stop ps-watcher`
4. Disable nginx
* `systemctl stop nginx`
* At this point, vps1 will stop responding to web requests, and the external server monitoring software will notice the server is down.
5. Take care of any changes, updates, etc needed to get vps1 fully operational.

At this point, you can either reboot the server or you can manually re-enable nginx.

6. Reboot the server
* `reboot`

OR

6. Start nginx
* `systemctl start nginx`
7. Start automatic process monitor
* `systemctl start ps-watcher`