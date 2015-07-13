## Initial Setup
`apt-get install proftpd`

Select `standalone` mode.

In `/etc/proftpd/proftpd.conf`, modify the following options:

* `ServerName "Primary COM Server"`
* `DefaultRoot "/var/www"`
* `User www-data`
* `Group www-data`
* Uncomment the `AuthOrder` line
* Uncomment the `Include` line for FTPS connections

In `/etc/proftpd/tls.conf`, modify the following options:

* Uncomment the `TLSEngine`, `TLSLog`, and `TLSProtocol` lines
* `TLSRSACertificateFile                   /etc/ssl/certs/med_ucf_edu_cert.crt`
* `TLSRSACertificateKeyFile                /etc/ssl/private/med_ucf_edu.2015.key`
* `TLSCACertificateFile                     /etc/ssl/certs/med_ucf_edu_interm.crt`
* `TLSRequired                             on`
* `TLSCipherSuite    ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:ECDHE-RSA-RC4-SHA:ECDHE-ECDSA-RC4-SHA:AES128:AES256:RC4-SHA:HIGH:!aNULL:!eNULL:!EXPORT:!DES:!3DES:!MD5:!PSK`
 * Note: cipher suite should be the same as nginx ssl_ciphers

## Adding New Users
* Users authenticate with system accounts. To add a new user, just add a new linux user on the server.

* adduser **newuser**

If the user is only going to use FTP and will not be granted an SSH login, then edit the `/etc/passwd` file, and change the login shell to `/usr/sbin/nologin`

## Resetting Passwords
Since FTP accounts are the same as linux accounts, use the <code>passwd **user**</code> command to set a new password.