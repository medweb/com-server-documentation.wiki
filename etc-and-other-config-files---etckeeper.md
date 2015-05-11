The `/etc` folder contains almost all of the server config files. Since these are so important, and yet also (generally) private, they are backed up and version controlled to a local-only repository.

The program `etckeeper` automatically tracks and commits all changes in the `/etc` directory and subdirectories. These commits happen at certain times:
* Manually (by running git commit while inside the `/etc/` folder)
* Daily, via cron-job (which is auto-installed when etckeeper is first set up)
* Apt package upgrades

If any of our config files get corrupted or accidentally deleted, this git repository serves as a local backup. It contains highly sensitive data, such as the `/etc/shadow` file (containing the linux system account password hashes), so it must never be pushed to a remote repository. It should also not be cloned onto a new server, since a new server may use different versions of config files.