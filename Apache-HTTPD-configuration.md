# Installation on Apache2 HTTPD

Install Apache, mod_ssl, mod_wsgi and mod_rewrite. Exact mechanism will depend
on your OS.

### Create an HTTPS certificate

We require that the web interface be accessed over secure HTTP rather than
normal HTTP. This is good practice, because you'll set up usernames and
passwords which will be used to log into the web interface and import
observations and/or change settings. It would be a bad idea to transmit these
credentials over an unencrypted connection.

However, secure HTTP requires a certificate. To obtain one for free, you have
two options. If your Pi Gazing installation has a hostname which is globally
visible across the internet, you can use LetsEncrypt to obtain a free and
trusted certificate. The tool `certbot` is an easy way to do this. 

If your Pi Gazing installation is only visible on your local network, then you
cannot use a certificate signed by LetsEncrypt. Instead, you can create a
self-signed certificate as follows:

```bash
sudo pi
cd /home/pi/pi-gazing/src/observatory_website/web_api
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout meteorpi_cert.key -out meteorpi_cert.pem
```

You'll be asked a series of questions such as your two-letter country code and
organisation name. These aren't terribly important and you can make up whatever
answers you like.

When you point a web browser at the web interface, you should expect to receive
a warning that the site uses a certificate that isn't trusted. This alarm is a
valid: you created the certificate yourself, and it's not created by some
trustworthy organisation who checked that you are who you say you are.

However, since this isn't your bank, you can proceed past this warning.
Usually, filed under "Advanced options" there's a button to add a security
exception and allow the browser to accept your dodgy home-made certificate.

### Virtual host configuration

Add the following file into `/etc/apache2/sites-available/` called
`pigazing.local.conf` (change this filename to match to your actual host name).
Once you've created it activate it using `sudo a2ensite pigazing.local.conf`.

````xml
<VirtualHost *:80>
        ServerName pigazing.local
        RewriteEngine on
        ReWriteCond %{SERVER_PORT} !^443$
        RewriteRule ^/(.*) https://%{HTTP_HOST}/$1 [NC,R,L]
</VirtualHost>
<VirtualHost *:443>
        DocumentRoot /home/pi/pi-gazing/src/observatory_website/dist
        ServerName pigazing.local
        SSLEngine On
        SSLCertificateFile    /home/pi/pi-gazing/src/observatory_website/web_api/pigazing_cert.pem
        SSLCertificateKeyFile /home/pi/pi-gazing/src/observatory_website/web_api/pigazing_cert.key
        WSGIPassAuthorization On
        WSGIDaemonProcess pigazingapplication user=www-data group=www-data threads=5 python-home=/home/pi/pi-gazing/virtualenv
        WSGIScriptAlias /api /home/pi/pi-gazing/src/observatory_website/web_api/pigazing_application.wsgi
        <Directory /home/pi/pi-gazing>
                AllowOverride All
                WSGIProcessGroup pigazingapplication
                WSGIApplicationGroup %{GLOBAL}
                Require all granted
        </Directory>
</VirtualHost>
````

### Create a virtual python environment to run the camera control scripts in

Set up a virtual environment and install the Pi Gazing server code into it:

```bash
cd /home/pi/pi-gazing/
./make_virtual_environment.sh
```

Configure the database (described elsewhere) and create the file store at
`/home/pi/pi-gazing/datadir/`. You may need to make this directory writable for
whatever user that is (e.g. `www-data`).
