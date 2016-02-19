Git must be installed on the server. We use GitHub as our source repository, and `git` is the command line client used to push and pull changes from our repos.

### Lastest version repository
To be able to `push` to a non-bare repository, we need the latest version of git. Install the apt repository for git to install the latest version.

```
sudo add-apt-repository ppa:git-core/ppa
sudo apt-get update
sudo apt-get install git
```

### git-up

A very handy git extension is (git-up), which safely pulls changes even when local changes have been made. This utility is written in ruby, so to install it, rubygems must also be added.

`apt-get install git ruby-dev rubygems-integration`

`gem install git-up`

When it's time to update our theme or other modules, `cd` into that directory and run `sudo -u www-data git up` to pull the changes from GitHub with the proper user permissions. Note: www-data must already have its ssh public key added to the GitHub "medweb" user to be able to pull changes.