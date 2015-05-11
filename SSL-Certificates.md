# Intro
The UCF servers use SSL certificates to encrypt communications for publicly hosted websites.

# Generating new certificates
When a new domain or subdomain is added, a new SSL certificate must be created.

## Linux commands
When the server must renew it's certificates, a new CSR (Certificate Signing Request) should be generated.

**Note**: run these commands as `root`.

1. Generate new key. Replace DOMAIN_NAME with domain and YEAR with 4 digit year.  
`openssl genrsa -out /etc/ssl/private/`**`DOMAIN_NAME`**`.`**`YEAR`**`.key 2048`

2. Create or modify the certificate parameters. Refer to existing config files to see examples.
Using an editor, edit `/etc/ssl/csr/`**`DOMAIN_NAME`**`.openssl.cnf`  
Example config:  
    ```
    [req]
    distinguished_name = req_distinguished_name
    req_extensions = v3_req
    
    [req_distinguished_name]
    countryName = Country Name (2 letter code)
    countryName_default = US
    stateOrProvinceName = State or Province Name (full name)
    stateOrProvinceName_default = FL
    localityName = Locality Name (eg, city)
    localityName_default = Orlando
    organizationalUnitName	= Organizational Unit Name (eg, section)
    organizationalUnitName_default	= My Company
    
    [ v3_req ]
    # Extensions to add to a certificate request
    basicConstraints = CA:FALSE
    keyUsage = nonRepudiation, digitalSignature, keyEncipherment
    subjectAltName = @alt_names
    
    [alt_names]
    DNS.1 = domain.name
    DNS.2 = subdomain.domain.name
    
    IP.1 = 1.2.3.4
    IP.2 = 4.3.2.1
    ```
3. Generate csr. This will be emailed to IT.  
`openssl req -new -out /etc/ssl/csr/`**`DOMAIN_NAME`**`.`**`YEAR`**`.csr -key /etc/ssl/private/`**`DOMAIN_NAME`**`.`**`YEAR`**`.key -config /etc/ssl/csr/`**`DOMAIN_NAME`**`.openssl.cnf`

4. Copy the CSR. Either dump the contents (`cat`, `nano`, etc then copy-paste) or `scp`/`rsync` the file.

5. When IT emails the public key, place it in the `/etc/ssl/certs/` folder.

6. Update all references in nginx config files to use the new key and crt.

## Renewals
Certificates will expire after a set period of time. We usually purchase a 3-year certificate.

These must be renewed before they are expired. If a certificate is not renewed, browsers will block users from our websites and warn them that the certificate is invalid.

There is no benefit to re-using old CSRs and private keys, even though you can. However, just like with passwords, it is a good idea just to re-generate the private key (which then necessitates a new CSR).

Therefore, simply follow the Linux Commands section to create a new certificate.

Do *not* delete old keys and certificates. They are very tiny in size, and it is better to keep them than running a delete command in the cert directory.

Old CSRs can be deleted without any problems. Once the certificate company sends us a public key, the CSR is no longer needed.

## Modifying current certificates
If a new subdomain is to be added to a current certificate, go through the Linux Commands section. Modify the openssl.cnf file and add the subdomain to the `DNS.# entries` section. When you email IT, specify all subdomains and IP addresses, not just the new one.