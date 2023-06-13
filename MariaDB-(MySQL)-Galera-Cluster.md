MariaDB Galera Clusters are made up of 3 or more nodes that all keep a MariaDB (or MySQL) database in sync. If one goes down, the system can continue to accept read and write queries. When the broken node is restored, it receives updates and resumes with no downtime to the overall database.

# Troubleshooting #

## Check disk space ##
Run a quick `df -h` on the server. If the hard drive is full, go to [this guide](https://github.com/medweb/com-server-documentation/wiki/Disk-space) instead. Otherwise, continue.

## Restarting a server ##
If a node needs to be restarted, or if the node has crashed or gotten disconnected, simply start the mysql service (`sudo service mariadb start`) and it will automatically reconnect to the cluster and sync any changes.
* Even if the initial server goes down, just run `sudo service mariadb start`.
* Do not add the flag `--wsrep-new-cluster` to the mysql start command as long as a single node of the cluster is still running.

### If the service mysql refuses/fails to start ###
* If all nodes go down, the cluster must be re-initialized. Use the node that was most recently active, as it will contain the most recent transactions. 
 * Start the mysql service with `sudo service mariadb start --wsrep-new-cluster`, then start the mysql service normally on all other nodes.
* If the databases refuse to sync, then the galera cache may have become corrupted. In that case, stop mysql on all nodes. 
 * Start mysql with the `--wsrep-new-cluster` variable on the node with the most recent data. Then, on all other nodes, delete the `/var/lib/mysql/galera.cache` and `/var/lib/mysql/grastate.dat` files, and then start mysql on those nodes normally. They will take longer to start up, since they are syncing the entire database with the current master, but then they should all be in sync again.

See [this tutorial][restore-galera] for more information.

#### Certificate expired
* If the date is after January 15, 2026, the encryption certificate has expired. A new private and public key must be created and installed.
 * (This is not currently enabled). @TODO enable ssl synchronization; write instructions for replacing certificate.
 * See this [tutorial about ssl in galera][ssl-galera] for more information.

## Limitations/Problems ##
The syncronization between galera cluster nodes only works on InnoDB databases. However, all built-in mysql tables are MyISAM. In particular, the user table.

This means that the mysql.user table **is not synchronized**! If you modify the mysql.user table directly, you must manually run the same command on all nodes.

However, if you follow the correct protocol for adding and modifying users, by using the `CREATE USER` and `GRANT ALL` commands, those **will** replicate. When running a Data Definition Language (DDL) command, Galera will replicate that command on all nodes automatically.

Therefore, use the DDL commands for modifying users. Do *not* modify the mysql.user table directly, or else your changes will not be synced across all nodes, and you will run into permissions issues on the other nodes.

[This documentation page][limitations] lists other limitations and differences for a Galera cluster vs a standalone MySql server.

## Setup Instructions ##
Use the following instructions (modified from [this source][setup]) to set up our servers.

Add the mariadb repository

Install the galera server
* `apt-get install mariadb-galera-server`
 * Set the root password when asked. For consistency's sake, set all nodes to use the same root password.

### Galera Configuration File ###
On each node, create the file `/etc/mysql/conf.d/galera.cnf` and use this template as a guide:
<pre>
[mysqld]
#mysql settings
binlog_format=ROW
default-storage-engine=innodb
innodb_autoinc_lock_mode=2
query_cache_size=0
query_cache_type=0
bind-address=0.0.0.0

#galera settings
wsrep_provider=/usr/lib/galera/libgalera_smm.so

#galera cluster configuration
wsrep_cluster_name="ucf_com_cluster"
wsrep_cluster_address="gcomm://<b>72.10.32.240</b>,<b>72.47.239.135</b>,<b>70.32.91.250</b>"

#galera synchronization configuration
wsrep_sst_method=rsync

#galera node configuration
wsrep_node_address="<b><u>72.10.32.240</u></b>"
wsrep_node_name="<b><u>vps1</u></b>"
wsrep_sst_donor=vps2,vps3,vps1
</pre>

* Replace **bolded** ip addresses with a comma-separated list of all node public ip addresses.
* Replace <u>**bolded and underlined**</u> values with the current machine's public ip address, and the machine name (human-readable, doesn't have to mean anything important)
** These two values are the only ones that will be different on each server's configuration file.

### iptables rules ###
* For synchronization to work, [certain ports][firewall] must be added to each node's iptables configuration. Use the following code block as a guide:

<pre>
###
# mysql/mariadb galera cluster ports
###

#vps1
-A INPUT -p tcp -m tcp --dport 3306 --source 72.10.32.240/32 -j ACCEPT
-A INPUT -p tcp -m tcp --dport 4567 --source 72.10.32.240/32 -j ACCEPT
-A INPUT -p udp -m udp --dport 4567 --source 72.10.32.240/32 -j ACCEPT
-A INPUT -p tcp -m tcp --dport 4568 --source 72.10.32.240/32 -j ACCEPT
-A INPUT -p tcp -m tcp --dport 4444 --source 72.10.32.240/32 -j ACCEPT

#vps2
-A INPUT -p tcp -m tcp --dport 3306 --source 72.47.239.135/32 -j ACCEPT
-A INPUT -p tcp -m tcp --dport 4567 --source 72.47.239.135/32 -j ACCEPT
-A INPUT -p udp -m udp --dport 4567 --source 72.47.239.135/32 -j ACCEPT
-A INPUT -p tcp -m tcp --dport 4568 --source 72.47.239.135/32 -j ACCEPT
-A INPUT -p tcp -m tcp --dport 4444 --source 72.47.239.135/32 -j ACCEPT

#vps3
-A INPUT -p tcp -m tcp --dport 3306 --source 70.32.91.250/32 -j ACCEPT
-A INPUT -p tcp -m tcp --dport 4567 --source 70.32.91.250/32 -j ACCEPT
-A INPUT -p udp -m udp --dport 4567 --source 70.32.91.250/32 -j ACCEPT
-A INPUT -p tcp -m tcp --dport 4568 --source 70.32.91.250/32 -j ACCEPT
-A INPUT -p tcp -m tcp --dport 4444 --source 70.32.91.250/32 -j ACCEPT

###
#
###
</pre>

* replace each section's ip address with one of the node's ip addresses
* every node should have the same iptables configuration. there is no need to remove the local machine's ip rule.

### debian.cnf password ###
Edit the `/etc/mysql/debian.cnf` file on each node. Ignore the warning about changing the values.

Copy the password from the primary/first node, and overwrite all other nodes' password fields with this password. Make sure that the password is copied from the server that will also be the server to initialize the cluster.
* the `debian-sys-maint` user is a database user, not a system user. since all nodes will initially copy the databases from the primary galera startup node, the passwords within the database for that user will all be the same.

### Initialize the cluster ###
Once all settings are set up, and the iptables rules are saved (and applied), it is time to start up the cluster.

Note that the first node to start the cluster will be the master at first, and all other nodes will connect to it and copy that first node's databases. If any nodes already have any databases, they will be **overwritten**.

Initialize the first node:
`sudo service mysql start --wsrep-new-cluster`

Initialize all other nodes:
` sudo service mysql start`

If all goes well, all nodes should now be in sync. You can test this by opening up a local mysql client connection on each node. Add a record on one node, then select the record on another. The sync should be near-instantaneous.

[setup]: https://blog.mariadb.org/installing-mariadb-galera-cluster-on-debian-ubuntu/
[firewall]: http://galeracluster.com/documentation-webpages/firewallsettings.html
[restore-galera]: https://www.percona.com/blog/2014/09/01/galera-replication-how-to-recover-a-pxc-cluster/
[ssl-galera]: http://system-eng.blogspot.com/2015/12/mariadb-galera-cluster-in-ubuntu-1404.html
[limitations]: http://galeracluster.com/documentation-webpages/limitations.html