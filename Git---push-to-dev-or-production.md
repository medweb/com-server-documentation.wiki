Instead of logging into the server and pulling git updates, we push to the remote branch from our local machines.

## Server initial setup ##

To do this, a new user `git` must be created, and the themes folder must be owned by git.

These commands will create the user git (set a good password), and then add other users to the git group. www-data must be added to be able to read the files, and stephen and matt are added to be able to login and push as the user.

```
sudo adduser git
sudo adduser www-data git
sudo adduser stephen git
sudo adduser matt git
```

The user git must be able to pull changes from github, so create an ssh key for that user.
 * `sudo -u git ssh-keygen`

Next, copy the public key to the medweb GitHub account.
 * `sudo -u git cat /home/git/.ssh/id_rsa.pub`

In GitHub, go to profile settings and add an ssh key.

## Clone instructions ##

Replace the various fields in the example, such as 'dev', 'YOUR-REPOSITORY', 'YOUR-THEME-NAME', and others as needed.

Run all commands as root (even the git clone command, as the root key is in our repo, but not the www-data key)

1. Clone the repository using 'root' to the folder '/var/www/repositories/dev'

  `cd /var/www/repositories/dev; git clone --bare git@github.com:medweb/YOUR-REPOSITORY.git`

2. Change the owner to 'www-data'

  `chown -R www-data. /var/www/repositories/dev/YOUR-REPOSITORY.git`

3. Create a Post-Receive hook that will push any files it receives to the actual web host directory

Example:
`nano YOUR-REPOSITORY.git/hooks/post-receive`
```
#!/bin/sh
GIT_WORK_TREE=/var/www/YOUR-WEBSITE/dev/wp-content/themes/YOUR-THEME-NAME git checkout -f
```
4. Mark the hook as executable

  `chmod +x YOUR-REPOSITORY.git/hooks/post-receive`

5. Make sure the GIT_WORK_TREE folder exists. If it doesn't, create an empty folder.

  ```
  mkdir -p /var/www/YOUR-WEBSITE/dev/wp-content/themes/YOUR-THEME-NAME
  chown www-data. /var/www/YOUR-WEBSITE/dev/wp-content/themes/YOUR-THEME-NAME
  ```

6. Give the `git` user access to the folder.

  ```
  setfacl -R -d -m u:git:rwx /var/www/nursing.ucf.edu/dev/wp-content/themes/YOUR-THEME-NAME
  setfacl -R -m u:git:rwx /var/www/nursing.ucf.edu/dev/wp-content/themes/YOUR-THEME-NAME
  ```

7. To push the repository the first time, simpy run the hook manually, or make a trivial change remotely
   and push the change to the branch.

  ```
  cd /var/www/repositories/dev/YOUR-REPOSITORY.git
  ./hooks/post-receive
  chown -R www-data. /var/www/YOUR-WEBSITE/dev/wp-content/themes/YOUR-THEME-NAME
  ```

For production, follow the same setup, but place the repository in the 'production' subfolder and
change the post-receive hook to point to the production folder. Similarly, for plugins, use the 'plugin' folder instead of the 'theme' folder.

## Client initial setup ##

Next, both stephen and matt have to add their ssh-key to the git user (or else they'll have to type the git user password everytime they push).

From their local machine, run this command.
 * `ssh-copy-id git@vps1.med.ucf.edu`

Next, from their local machine, run the following inside the theme directory in order to add a new remote push destination.
 * `git remote add dev ssh://git@vps1.med.ucf.edu:32/var/www/med.ucf.edu/dev/wp-content/themes/`
 * `git remote add production ssh://git@vps1.med.ucf.edu:32/var/www/med.ucf.edu/production/wp-content/themes/`

### Client - push to dev or production ###

From then on, to push to dev, on their local machine, type this:
 * `git push dev master` or `git push dev otherbranch`

Similarly, push to production by typing:
 * `git push production master` or `git push production otherbranch`