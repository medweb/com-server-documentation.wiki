For any new primary or sub domain, the first step is creating DNS records. Email the IT department with the new domain names. They should be created as CNAME records that point to `med.ucf.edu`. This way, if we ever need to change server ip addresses, only the `med.ucf.edu` record must change, not every subdomain.

After getting DNS set up, follow these instructions to add a new website/domain.

## New SubDomain or Primary Domain to an existing Website

### New WordPress multisite
Likely no server-side configuration changes will be needed. All you must do is go to the Network Admin control panel in your WordPress site. Go to Sites->Add New, and add a new site from there.

### New domain for redirects
The easiest addition is a new domain that merely redirects to a current domain. For example, we have `ucfhealth.com`. If we hadn't already acquired `ucfhealth.org` and just now wanted to add it, all that is needed is modifying the appropriate nginx config file.

#### Redirect Only
WordPress automatically redirects any aliased domains to the primary domain (in fact, it is nearly impossible to do otherwise). If this is all you want, follow the Mirror Only instructions.

Otherwise, for a standalone site, you'll need to add a new server block inside an nginx config.

<pre>
server {
	listen 80;
	server_name <b>NEW_SKELETON</b>.com;
	return 301 http://<b>OLD_SKELETON</b>.com$request_uri;
}
</pre>

You can also create an https redirect, but that requires a new ssl certificate with the new domain added as a Subject Alternative Name entry, which is likely overkill for a simple 301 redirect.

#### Mirror Only
If you want the website to be duplicated, all you need to do is add a new `server_name` directive in the appropriate nginx config. When users go to that site, it will not redirect, but rather show the same content. Note, however, that any absolute links will cause the user to move to the original site; only relative links will keep them on the same domain name (as seen in the browser url bar).

## New Website and Primary Domain
A new primary domain takes many steps, since everything must be created from scratch.

1. Create the web directory.
2. Create the nginx config.
3. Modify the lsyncd syncronization config to include the new web directory.
4. If running a secure site, create the SSL key and CSR, give IT the CSR, and copy the certificate they provide.
5. If a database is required (for example, a separate new WordPress site), create the database and appropriate db user.
6. Create or modify any backup scripts for the files.
7. Create or modify any backup scripts for the database (if used).
### Nginx config
Copy the appropriate nginx config from here. Replace <b>SKELETON</b> with the domain name.

#### WordPress Https Secure
Along with replacing <b>SKELETON</b>, make sure the `ssl_certificate` and `ssl_certificate_key` locations are valid.

<pre>
# To create a new website, copy this skeleton file
# and change the <b>SKELETON</b> domain name.
# If any subdomains are needed, list them with
# multiple <i>server_name</i> directives.

include /etc/nginx/templates/wordpress_map;

# force https via permanent redirect. duplicate the <i>server_name</i> directives
server {
	listen 80;
	server_name <b>SKELETON</b>.com;
	server_name <b>SKELETON</b>.org; # the same config can listen on multiple primary domains as well
	server_name www.<b>SKELETON</b>.com; # list any other subdomains
	server_name *.<b>SKELETON</b>.com; # wildcard
	return 301 https://$server_name$request_uri;
}

# duplicate the <i>server_name</i> directives
server {
	listen 443 ssl;
	server_name <b>SKELETON</b>.com;
	server_name <b>SKELETON</b>.org; # the same config can listen on multiple primary domains as well
	server_name www.<b>SKELETON</b>.com; # list any other subdomains
	server_name *.<b>SKELETON</b>.com; # wildcard

	ssl on;
	ssl_certificate /etc/ssl/certs/<b>SKELETON</b>.com.chained.crt;
	ssl_certificate_key /etc/ssl/private/<b>SKELETON</b>.<u>2015</u>.key;
	
	include /etc/nginx/conf.d/ssl_ciphers;

	access_log /var/log/nginx/<b>SKELETON</b>.com.access_log;
	error_log /var/log/nginx/<b>SKELETON</b>.com.error_log;

	root /var/www/<b>SKELETON</b>.com/; # root web directory

	# Default configuration for WordPress.
	include /etc/nginx/conf.d/wordpress;
}
</pre>

#### WordPress Http Unsecure
<pre>
# To create a new website, copy this skeleton file
# and change the <b>SKELETON</b> domain name.
# If any subdomains are needed, list them with
# multiple <i>server_name</i> directives.

include /etc/nginx/conf.d/wordpress_map;

server {
	listen 80;
	server_name <b>SKELETON</b>.com;
	server_name <b>SKELETON</b>.org; # the same config can listen on multiple primary domains as well
	server_name www.<b>SKELETON</b>.com; # list any other subdomains
	server_name *.<b>SKELETON</b>.com; # wildcard

	access_log /var/log/nginx/<b>SKELETON</b>.com.access_log;
	error_log /var/log/nginx/<b>SKELETON</b>.com.error_log;

	root /var/www/<b>SKELETON</b>.com/; # root web directory

	# Default configuration for WordPress.
	include /etc/nginx/conf.d/wordpress;
}
</pre>

#### Non WordPress Sites
1. Copy the same skeleton file from the appropriate WordPress section (depending on if you are using https or just http).
2. Remove the first include directive (wordpress_map)
3. Remove the last include directive (wordpress)

If you need to process PHP instead of just plain html, look online for appropriate configs.

