To update WordPress core, database, and plugins from the command line, the package [wpcli](http://wp-cli.org/) needs to be installed. Once installed, WordPress can be updated from the command line, allowing for scripts to update the site as well.

## Installation ##
As root, download the latest debian package version of wpcli, and use dpkg to install it.

* `wget https://github.com/wp-cli/builds/raw/gh-pages/deb/php-wpcli_0.22.0_all.deb`
* `dpkg -i php-wpcli_0.22.0_all.deb`

## Usage ##
Change your working directory into the WordPress root folder of the site you wish to update.

* `cd /var/www/med.ucf.edu/dev`

All of the following commands should be run as user `www-data`. Therefore, they have been prepended with `sudo -u www-data`.

### Update Core
* `sudo -u www-data wp core update`

Note: everytime you update core, you should follow with a database update.

### Update Database
* `sudo -u www-data wp core update-db`

#### Update Network Database
For multisites (such as COM), add the network flag.
* `sudo -u www-data wp core update-db --network`

### Update All Plugins
This will update all plugins, including plugins on a network site.
* `sudo -u www-data wp plugin update --all`
