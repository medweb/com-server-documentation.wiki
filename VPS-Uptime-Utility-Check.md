If the website goes down, or a monitoring alert is received, this utility site can be used to check specific issues on the servers.

http://vps1.med.ucf.edu

http://vps2.med.ucf.edu

### Check nginx
The home page, index.html, is a simple html file that proves nginx is running. If an error is thrown trying to show the home page, then nginx is not running correctly.
* Problem: Unable to connect to server
* Solution: Restart the nginx process. `sudo service nginx restart`

### Check PHP
Uses a single php `echo` command. If there is no php interpreter running, this page will throw an error. This likely means that both the `php5-fpm` and `hhvm` services are not running. If this page renders correctly, at least one of those interpreters is running correctly.
* Problem: 502 Server Error
* Solution: Restart both hhvm and php5-fpm. `sudo service php5-fpm restart; sudo service hhvm restart`

### Check php5-fpm
A php page that runs explicitly using the php5-fpm interpreter. If it renders correctly, then php5-fpm is running properly.
* Problem: 502 Server Error
* Solution: Restart php5-fpm. `sudo service php5-fpm restart`

### Check hhvm
A php page that runs explicitly using the hhvm interpreter. If it renders correctly, then hhvm is running properly.
* Problem: 502 Server Error
* Solution: Restart php5-fpm. `sudo service hhvm restart`

### Check mysql
A php page that runs a select query on a test database. If it renders correctly, then mysql is running. If it fails, then the mysql process has crashed.
* Problem: 500 Server Error
* Solution: Restart mysql. `sudo service mysql restart`
* Problem: 502 Server Error
* Solution: Restart php5-fpm. `sudo service php5-fpm restart`

### Switch to VPS1
A link to check these processes on vps1.med.ucf.edu

### Switch to VPS2
A link to check these processes on vps2.med.ucf.edu
