By design, the database is designed to run on multiple servers, together forming a galera cluster. If one server goes down or reboots, it can rejoin the cluster when it restarts. But if too many computers go down, the cluster itself will go into a failsafe mode that needs to be reset in order for it to allow connections again.

The cluster is held up by a minimum of 3 servers, which is why we have vps1, vps2, and vps3.

## Shutdown database
Run these commands for vps1, vps2, and vps3. Open up a new command terminal for each server, as they'll each need commands run afterwards.

1. SSH to the server
* `ssh vps1.med.ucf.edu -P 32`
2. Disable process monitor
* `systemctl stop ps-watcher`
3. Shut down mariadb if there are any currently running.
* `systemctl stop mariadb`
* `kill $(ps aux | grep '[m]aria' | awk '{print $2}')`

## Determine the server that can bootstrap the cluster.
Run this command on each server. 

`cat /var/lib/mysql/grastate.dat`

Hopefully, one of the servers will have `safe_to_bootstrap: 1`. The rest will have `safe_to_bootstrap: 0`. If not, follow the Force safe_to_bootstrap section. 

### Force safe_to_bootstrap
Skip this section if a server already has `safe_to_bootstrap: 1` in its grastate.dat file.

If all servers have that parameter set to `0`, then you'll need to manually set one of the servers to be the bootstrap. Note: this can cause recent data loss. Choose the server that was most recently hosting the website.

If vps1 had been offline for a while, choose vps2. Otherwise, your best bet is to choose vps1, as that's the primary server.

* `nano /var/lib/mysql/grastate.dat`
* Edit the parameter
* Save and exit
* `{ctrl}+x`
* `y`
* `{enter}`

## Bootstrap the galera cluster
Run the following command on the server that has `safe_to_bootstrap: 1`.

* `service mariadb start --wsrep-new-cluster`

If that command fails, you'll need to google the error message and attempt to debug. Having the cluster fail to start at this point is outside of this document's steps (sorry).

Assuming that the service started correctly, you should be able to reboot the other servers. They'll automatically rejoin and sync up with the cluster. When all 3 are fully synced, you should be able to see that status on the vps status page in the database section.

* [VPS status page](https://vps1.med.ucf.edu/db.php)
* You should see the following text at the top: `wsrep_cluster_size: 3`

