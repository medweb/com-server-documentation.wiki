# Adding New Users

* Users authenticate with system accounts. To add a new user, just add a new linux user on the server, specifying the FTP location as the user's home directory. Then add that user to the `proftp` and `www-data` groups.

* <code>adduser <b>newuser</b> --home /var/www/<b>ftp_location</b>/</code>
* <code>adduser <b>newuser</b> proftp</code>
* <code>adduser <b>newuser</b> www-data</code>

If the user is only going to use FTP and will not be granted an SSH login, then edit the `/etc/passwd` file, and change the login shell to `/usr/bin/passwd`. This lets the user login via ssh for the sole purpose of changing their password.

Next, edit the `/etc/ssh/sshd_config` file and add the new user at the end of the file (for SFTP).

<pre>
Match User <b>newuser</b>
  ChrootDirectory %h
  ForceCommand internal-sftp
  AllowTcpForwarding no
  PermitTunnel no
  X11Forwarding no
</pre>

Then, add a new config file in `/etc/proftpd/conf.d/`:

<pre>
DefaultRoot	/var/www/ftp_location/	<b>newuser</b>
&lt;Directory /var/www/<b>ftp_location</b>&gt;
	UserOwner "www-data"
	GroupOwner "proftp"
	Umask 002 002 
	&lt;Limit ALL&gt;
		DenyGroup !proftp
		AllowAll
	&lt;/Limit&gt;
&lt;/Directory&gt;
</pre>

Finally, you must make root own <code>/var/www/<b>ftp_location</b>/</code>.

<code>chown root.root /var/www/<b>ftp_location</b>/</code>

Then you must add a new directory `files` inside the ftp_location. This is where your FTP users will actually read and write files. Due to chrooting and ownership by root, they cannot modify files in the base directory and must navigate to the files directory.

<code>mkdir /var/www/<b>ftp_location</b>/files</code>

<code>chown www-data.www-data /var/www/<b>ftp_location</b>/files</code>

Restart proftpd and ssh.

`service ssh restart`

`server proftpd restart`

To actually use these files in a web server, create a symlink to the files directory.

<code>ln -s /var/www/<b>ftp_location</b>/files /var/www/<b>site</b>/production/files</code>

## Resetting Passwords
Since FTP accounts are the same as linux accounts, use the <code>passwd **user**</code> command to set a new password.

# Dreamweaver and SFTP
Dreamweaver seems to be unable to connect with proftp using ftps. Therefore, for edtech, SFTP was enabled.

First, create the system user `edtech` as described above, adding them to the `proftp` and `www-data` groups.

In `/etc/ssh/sshd_config`, edit the Subsystem line from this:
```
Subsystem sftp /usr/lib/openssh/sftp-server
```
to this: 
```
#Subsystem sftp /usr/lib/openssh/sftp-server
Subsystem sftp internal-sftp
```

Then, at the bottom of the same file, add these settings to allow sftp for a specific user and lock them into a specific directory:
```
Match User edtech
  ChrootDirectory /var/www/edtech
  ForceCommand internal-sftp
  AllowTcpForwarding no
  PermitTunnel no
  X11Forwarding no
```

Note: the directory `/var`, `/var/www`, and `/var/www/edtech` must all be owned by user and group `root`. This won't affect nginx's ability to display the files, as long as the directories are also all given read and execute privileges for "other".

Next, create the web directory inside the edtech folder. The group sticky bit is set so that all files uploaded by the user are automatically owned by the www-data user, instead of edtech.
```
mkdir /var/www/edtech/edtech.med.ucf.edu
chown www-data.www-data /var/www/edtech/edtech.med.ucf.edu
chmod g+s /var/www/edtech/edtech.med.ucf.edu
```

Copy any existing files into that new directory, and make sure to update the ownership privileges.
```
cp -R existing_files/* /var/www/edtech/edtech.med.ucf.edu
chown -R www-data.www-data /var/www/edtech/edtech.med.ucf.edu
chmod -R g=u /var/www/edtech/edtech.med.ucf.edu
```

## Dreamweaver client login
* Host: vps1.med.ucf.edu
* Port: 32
* User: edtech
* Password: {password}
* Protocol: SFTP

# Initial Setup
`apt-get install proftpd`

Select `standalone` mode.

In `/etc/proftpd/proftpd.conf`, modify the following options:

* `ServerName "Primary COM Server"`
* `DefaultRoot ~`
* `User www-data`
* `Group www-data`
* Uncomment the `AuthOrder` line
* Uncomment the `Include` line for FTPS connections
* Add the following code block to the end of the file. This enables the ability to set the default user owner on new files.

```
<IfModule mod_cap.c>
CapabilitiesEngine off
</IfModule>
```

In `/etc/proftpd/tls.conf`, modify the following options:

* Uncomment the `TLSEngine`, `TLSLog`, and `TLSProtocol` lines
* `TLSRSACertificateFile                   /etc/ssl/certs/med_ucf_edu_cert.crt`
* `TLSRSACertificateKeyFile                /etc/ssl/private/med_ucf_edu.2015.key`
* `TLSCACertificateFile                     /etc/ssl/certs/med_ucf_edu_interm.crt`
* `TLSRequired                             on`
* `TLSCipherSuite    ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:ECDHE-RSA-RC4-SHA:ECDHE-ECDSA-RC4-SHA:AES128:AES256:RC4-SHA:HIGH:!aNULL:!eNULL:!EXPORT:!DES:!3DES:!MD5:!PSK`
 * Note: cipher suite should be the same as nginx ssl_ciphers

Create the new group `proftp`. Then, change the group ownership of the files directory.

* `addgroup proftp`
* `chown -R www-data.proftp /var/www/med.ucf.edu/production/files`

Create the proftp configuration for the med directory.
* Create the file `/etc/proftpd/conf.d/med-files.conf` with the following config:

```
DefaultRoot     /var/www/med.ucf.edu/    sudo
<Directory /var/www/med.ucf.edu/production/files>
	UserOwner "www-data"
	GroupOwner proftp
	Umask 002 002 
	<Limit ALL>
		DenyGroup !proftp
		AllowAll
	</Limit>
</Directory>
``` 

Create the proftp configuration for the edtech directory.
* Create the file `/etc/proftpd/conf.d/edtech-files.conf` with the following config:

```
DefaultRoot     /var/www/edtech.med.ucf.edu/    edtech
<Directory /var/www/edtech.med.ucf.edu>
	UserOwner "www-data"
	GroupOwner proftp
	Umask 002 002 
	<Limit ALL>
		DenyGroup !proftp
		AllowAll
	</Limit>
</Directory>
``` 