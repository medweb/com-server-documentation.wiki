If the website goes down, or a monitoring alert is received, this utility site can be used to check specific issues on the servers.

https://vps1.med.ucf.edu

https://vps2.med.ucf.edu

https://vps3.med.ucf.edu

### Check nginx
The home page, index.html, is a simple html file that proves nginx is running. If an error is thrown trying to show the home page, then nginx is not running correctly.
* Problem: Unable to connect to server
* Solution: Restart the nginx process. `sudo systemctl restart nginx`

### Check PHP
Uses a single php `echo` command. If there is no php interpreter running, this page will throw an error. This likely means that the `php-fpm`  service is not running. If this page renders correctly, at least one of those interpreters is running correctly.
* Problem: 502 Server Error
* Solution: Restart php-fpm. `sudo systemctl restart php8.1-fpm`

### Check php8.1-fpm
A php page that runs explicitly using the php5-fpm interpreter. If it renders correctly, then php8.1-fpm is running properly.
* Problem: 502 Server Error
* Solution: Restart php-fpm. `sudo systemctl restart php8.1-fpm`

### Check mysql
A php page that runs a select query on a test database. If it renders correctly, then mariadb is running. If it fails, then the mariadb process has crashed.
* Problem: 500 Server Error
* Solution: Restart mariadb. `sudo systemctl restart mariadb`
* Problem: 502 Server Error
* Solution: Restart php-fpm. `sudo systemctl restart php8.1-fpm`

### Switch to VPS1
A link to check these processes on vps1.med.ucf.edu

### Switch to VPS2
A link to check these processes on vps2.med.ucf.edu

### Switch to VPS3
A link to check these processes on vps3.med.ucf.edu
