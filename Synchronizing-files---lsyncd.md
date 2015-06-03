To keep the primary and secondary server web files in sync, a service called 'lsyncd' is used.

Lsyncd uses rsync to copy, move, and delete files from the source to destination. However, instead of running a cron job every X minutes, lsyncd instead uses linux kernel hooks to get notifications when any file within a directory has been changed. This way, syncs happen almost instantly (lsyncd by default queues up any sync commands in 20 second blocks so that adding tons of new files doesn't spawn a copy of rsync for each file).

After installing, you must create the directory `/etc/lsyncd`, and then create the file `/etc/lsyncd/lsyncd.conf.lua`. Then, configure each source and destination profile.

* Note: Lua comments start with `--`. Multiline comments start with "--\[\[" and end with "--\]\]".

<pre>
settings {
	logfile = "/var/log/lsyncd/lsyncd.log",
	statusFile = "/var/log/lsyncd/lsyncd.status"
}

-- profile 1. local -> remote_hostname1 sync
directory = "/var/www/<b>web_folder</b>/"
remote_host = "remote_hostname1"
sync {
	default.rsync, 
	source = directory, 
	target = remote_host .. ":" .. directory,
	delete="running", -- prevents deletion of files on startup (ie when the local server comes back online, don't delete files that are new on the remote)
	rsync = {
		rsh = "ssh -p 22" -- define port this way. this way, you can specify a non-standard port.
	}
}
-- profile 2. local -> remote_hostname2 sync
directory = "/var/www/<b>web_folder2</b>/"
remote_host = "remote_hostname2"
sync {
	default.rsync, 
	source = directory, 
	target = remote_host .. ":" .. directory,
	delete="running",
	rsync = {
		rsh = "ssh -p 22"
	}
}
</pre>

After creating or modifying this config file, you must restart the lsyncd process (service lsyncd restart).

## notes 
The 'default.rsyncssh' method uses ssh commands to move and delete
 files. this is good if the source moves a lot of files around,
 but it causes any deletions to happen before sync. that is bad
 for our use case, since we'd rather have the delete occur during
 or after the rsync command so that the destination never has
 missing files.

 This is just personal preference, though. if, for example, you
 move 'wp-config.php' to 'wp-config.php2' and 'watch ls' the 
 destination, you'll see that wp-config.php gets removed, and 
 the new file 'wp-config.php2' doesn't show up until a couple
 seconds later. extrapolate to a large set of files, and the
 sync command could take a long time to finish, during which time
 the original files are just gone on the destination.
 the 'default.rsync' method, on the other hand, uses rsync
 to do everything. if you rename a folder with lots of files,
 the sync may take a while. but all the moves (aka delete and copy)
 happen in-place, and rsync can even specify to do all deletions
 at the end, after new files are synced.

Example of rsyncssh:

```
sync {
	default.rsyncssh, 
	source = "/var/www/web_folder/", 
	host = "remote_hostname", 
	targetdir = "/var/www/web_folder/",
	ssh = {
		port = 22
	},
	delete="running",
}
```

