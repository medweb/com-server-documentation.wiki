### Check disk space
After logging into the server, run this command to get an idea of the free disk space.
`df -h`

```bash
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           795M  1.1M  794M   1% /run
/dev/vda1       155G  124G   32G  80% /
tmpfs           3.9G     0  3.9G   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
/dev/vda15      105M  6.1M   99M   6% /boot/efi
/dev/sda        200G   76G  125G  38% /mnt/volume_nyc1_01
tmpfs           795M  4.0K  795M   1% /run/user/0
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