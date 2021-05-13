### Check disk space
After logging into the server, run this command to get an idea of the free disk space.
`df -h`

```bash
Filesystem         Size  Used Avail Use% Mounted on
/dev/ploop41708p1  152G  137G  8.8G  95% /
none               8.0G     0  8.0G   0% /sys/fs/cgroup
none               8.0G     0  8.0G   0% /dev
tmpfs              8.0G     0  8.0G   0% /dev/shm
tmpfs              1.7G  196K  1.6G   1% /run
tmpfs              5.0M     0  5.0M   0% /run/lock
none               8.0G     0  8.0G   0% /run/shm
tmpfs              1.6G     0  1.6G   0% /run/user/0
```

The largest partition is the one we care about, as that houses the database, web files, backups, configs, and most of the operating system.

Note the `Avail` and `Use%` numbers. The hard drive should be below 90% usage. If it goes above that, we need to delete files.

### ncdu - find where space has gone
`df` shows how much space is taken. To find out exactly what folders are using up space, run the interactive command `ncdu`.

`ncdu /`

After scanning the filesystem, this interactive command will let you view the filesystem and shows you which folders are taking up the most space.

#### backups folder

Note, the backups folder is a bit tricky. When viewing `/var/backups/nightly/`, you'll see the correct size that all backups cumulatively take up on the drive.

However, when you go into one of the specific daily backup folders, the total space used by each individual daily backup will appear to be much greater. This is because the backups use hardlinks to point to any files that are duplicated/unchanged between backups. 

This means if you delete a 10gb backups, you will most likely only recover a fraction of that on the hard drive.

Still, it is a good idea to delete older backups if the hard drive is getting full. The nightly backup script does this automatically, but you can manually prune older backups if needed. If possible, keep at least the most recent several days of backups for each site.

#### logs folder
Sometimes, log files get extremely large. You can delete files in `/var/log/nginx` and `/var/log/mysql` without any issue. If other folders within `/var/log` are eating up a huge amount of space, it is likely fine to delete those files as well.

Be sure to keep the folder around, though. Only delete the files. Some programs will have issues if the root folder is deleted.

### Emergency disk space
If the filesystem gets 100% full, sometimes the server won't even boot up, or ssh connections will fail. In this case, you need to login to media temple and go to the server admin page. In there is a section for an emergency extra hard drive space.

Once activated, you should be able to then go into another admin section to boot up the server. Login and delete files to bring down the space immediately, so that the extra space itself doesn't get used up.