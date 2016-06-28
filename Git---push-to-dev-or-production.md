Instead of logging into the server and pulling git updates, we push to the remote branch from our local machines.

### Server initial setup ###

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

#### Clone instructions

Finally, pull the theme using the git user, and add a config setting to allow remote pushes.
 * `sudo -u git git clone git@github.com:medweb/Themes.git /var/www/med.ucf.edu/dev/wp-content/themes`
 * `cd /var/www/med.ucf.edu/dev/wp-content/themes` 
 * `sudo -u git git config receive.denyCurrentBranch updateInstead`

#### Existing repository instructions

For a repository that already exists, change the ownership of files to user `git`, then update the config to allow remote pushes.
 * `sudo chown -R git.git /var/www/med.ucf.edu/dev/wp-content/themes`
 * `cd /var/www/med.ucf.edu/dev/wp-content/themes` 
 * `sudo -u git git config receive.denyCurrentBranch updateInstead`

### Client initial setup ###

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