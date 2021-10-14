## Obtaining a certificate
- Generate Certificate Signing Request (CSR)
  - `openssl req -nodes -newkey rsa:2048 -keyout www_example_com.key -out www_example_com.csr`
- Upload CSR to Certificate Authority (CA).  Ex. GoDaddy
- Go through verification process and download certificates as .zip
- Extract and concatenate all of the .crt files in .zip from your CA into one file (order of files is important)
  - `cat d008dc88914a2fb9.crt gd_bundle-g2-g1.crt > concat.crt`
- Upload `www_example_com.key` and `concat.crt` to hosting via admin interface (ex. Google Cloud)

Reference
- https://cloud.google.com/appengine/docs/using-custom-domains-and-ssl?hl=en#obtaining_a_certificate
- https://devcenter.heroku.com/articles/ssl-endpoint#acquire-ssl-certificate
- https://www.godaddy.com/help/generating-a-certificate-signing-request-csr-apache-2x-5269

## Most common commands
### General OpenSSL Commands
These commands allow you to generate CSRs, Certificates, Private Keys and do other miscellaneous tasks.

- Generate a new private key and Certificate Signing Request
```
openssl req -out CSR.csr -new -newkey rsa:2048 -nodes -keyout privateKey.key
```

- Generate a self-signed certificate (see How to Create and Install an Apache Self Signed Certificate for more info)
```
openssl req -x509 -sha256 -nodes -days 365 -newkey rsa:2048 -keyout privateKey.key -out certificate.crt
```

- Generate a certificate signing request (CSR) for an existing private key
```
openssl req -out CSR.csr -key privateKey.key -new
```

- Generate a certificate signing request based on an existing certificate
```
openssl x509 -x509toreq -in certificate.crt -out CSR.csr -signkey privateKey.key
```

- Remove a passphrase from a private key
```
openssl rsa -in privateKey.pem -out newPrivateKey.pem
```
Encrypted private keys will look like the following:
```
-----BEGIN RSA PRIVATE KEY-----
Proc-Type: 4,ENCRYPTED
DEK-Info: DES-EDE3-CBC,....
....
-----END RSA PRIVATE KEY-----
```

### Checking Using OpenSSL
If you need to check the information within a Certificate, CSR or Private Key, use these commands. You can also check CSRs and check certificates using our online tools.

- Check a Certificate Signing Request (CSR)
```
openssl req -text -noout -verify -in CSR.csr
```

- Check a private key
```
openssl rsa -in privateKey.key -check
```

- Check a certificate
```
openssl x509 -in certificate.crt -text -noout
```

- Check a PKCS#12 file (.pfx or .p12)
```
openssl pkcs12 -info -in keyStore.p12
```

### Debugging Using OpenSSL
If you are receiving an error that the private doesn't match the certificate or that a certificate that you installed to a site is not trusted, try one of these commands. If you are trying to verify that an SSL certificate is installed correctly, be sure to check out the SSL Checker.

- Check an MD5 hash of the public key to ensure that it matches with what is in a CSR or private key
```
openssl x509 -noout -modulus -in certificate.crt | openssl md5
openssl rsa -noout -modulus -in privateKey.key | openssl md5
openssl req -noout -modulus -in CSR.csr | openssl md5
```

- Check an SSL connection. All the certificates (including Intermediates) should be displayed
```
openssl s_client -connect www.paypal.com:443
```

### Converting Using OpenSSL
These commands allow you to convert certificates and keys to different formats to make them compatible with specific types of servers or software. For example, you can convert a normal PEM file that would work with Apache to a PFX (PKCS#12) file and use it with Tomcat or IIS. Use our SSL Converter to convert certificates without messing with OpenSSL.

- Convert a DER file (.crt .cer .der) to PEM
```
openssl x509 -inform der -in certificate.cer -out certificate.pem
```

- Convert a PEM file to DER
```
openssl x509 -outform der -in certificate.pem -out certificate.der
```

- Convert a PKCS#12 file (.pfx .p12) containing a private key and certificates to PEM
```
openssl pkcs12 -in keyStore.pfx -out keyStore.pem -nodes
```
You can add -nocerts to only output the private key or add -nokeys to only output the certificates.

- Convert a PEM certificate file and a private key to PKCS#12 (.pfx .p12)
```
openssl pkcs12 -export -out certificate.pfx -inkey privateKey.key -in certificate.crt -certfile CACert.crt
```

https://www.sslshopper.com/article-most-common-openssl-commands.html

## Howto convert a PFX to a seperate .key/.crt file
- Extract private key:
  - `openssl pkcs12 -in [domain.pfx] -nocerts -nodes -out [domain.key]`
- Extract the certificate:
  - `openssl pkcs12 -in [domain.pfx] -clcerts -nokeys -out [domain.crt]`
- Extract Certificate Authority (CA) certificate (optional?):
  - `openssl pkcs12 -in [domain.pfx] -cacerts -nodes -nokeys -out [domain-ca.crt]`


## Convert private key to PEM format
- `openssl rsa -in [keyfile-encrypted.key] -outform PEM -out [keyfile-encrypted-pem.key]`

## Remove password from private key
- `openssl rsa -in original.key -out new.key` then enter `original.key`'s password


## Create PKCS12 from public/private PEM certificates
- `openssl pkcs12 -export -in cert.pem -inkey key.pem -out tomcat.p12 -name tomcat -CAfile cacert.pem -caname root -chain`

## Convert PKCS12 to JKS
- `keytool -importkeystore -srckeystore tomcat.p12 -srcstoretype PKCS12 -deststoretype JKS -destkeystore tomcat.jks`

## Adding trusted root certificates to the server

### Mac OS X

Add
```
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain ~/new-root-certificate.crt
```

Remove
```
sudo security delete-certificate -c "<name of existing certificate>"
```

### Windows

Add
```
certutil -addstore -f "ROOT" new-root-certificate.crt
```

Remove
```
certutil -delstore "ROOT" serial-number-hex
```

### Linux (Ubuntu, Debian)

Add
- Copy your CA to `/usr/local/share/ca-certificates`
  - `sudo cp foo.crt /usr/local/share/ca-certificates/foo.crt`
- Update the CA store: `sudo update-ca-certificates`

Remove
- Remove CA file from `/usr/local/share/ca-certificates`
- Update the CA store: `sudo update-ca-certificates --fresh`


Reference
- https://www.digitalocean.com/community/tutorials/openssl-essentials-working-with-ssl-certificates-private-keys-and-csrs
- https://www.digicert.com/ssl-support/pem-ssl-creation.htm
- http://serverfault.com/questions/9708/what-is-a-pem-file-and-how-does-it-differ-from-other-openssl-generated-key-file
- https://www.markbrilman.nl/2011/08/howto-convert-a-pfx-to-a-seperate-key-crt-file/
- http://stackoverflow.com/questions/8774574/how-can-i-convert-a-pfx-certificate-file-for-use-with-apache-on-a-linux-server
- http://shib.kuleuven.be/docs/ssl_commands.shtml
- https://gist.github.com/ericharth/8334664
- http://info.ssl.com/article.aspx?id=12149
- http://kb.kerio.com/product/kerio-connect/server-configuration/ssl-certificates/adding-trusted-root-certificates-to-the-server-1605.html

---

- `openssl genrsa -aes256 -out ca-key.pem 2048`
- `openssl req -new -x509 -days 365 -key ca-key.pem -sha256 -out ca.pem`
- `openssl genrsa -out server-key.pem 2048`
- `openssl req -new -key server-key.pem -subj "/CN=localhost" -out server.csr`

- `openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/ssl/nginx.key -out /etc/nginx/ssl/nginx.crt`

## Setup your own certificate authority
- http://www.area536.com/projects/be-your-own-certificate-authority-with-openssl/
- http://www.davidpashley.com/articles/becoming-a-x-509-certificate-authority/
- http://stackoverflow.com/questions/11996229/whats-wrong-with-being-your-own-certificate-authority-and-self-signing-for-your


## Reference
- http://stackoverflow.com/questions/6157550/what-is-the-difference-between-a-pkcs12-keystore-and-a-pkcs11-keystore
- https://en.wikipedia.org/wiki/PKCS
- https://movingtohttps.com/
- https://www.troyhunt.com/new-pluralsight-course-what-every-developer-must-know-about-https/
- [Dissecting an SSL certificate](https://jvns.ca/blog/2017/01/31/whats-tls/)
- https://www.madboa.com/geek/openssl/

## Testing tools
- https://www.ssllabs.com/
- https://httpsecurityreport.com/
- https://mozilla.github.io/server-side-tls/ssl-config-generator/