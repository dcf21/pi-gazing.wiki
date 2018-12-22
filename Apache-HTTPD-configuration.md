# Installation on Apache2 HTTPD

Install Apache, mod_ssl, mod_wsgi and mod_rewrite. Exact mechanism will depend
on your OS.

To run over HTTPS, which is essential as we use basic authorization headers
which would otherwise result in passwords being transmitted in cleartext you'll
need a certificate. Either do it properly and pay up for one, or generate a
horrible self-signed certificate, placing the files in `/home/pigazing`:

```
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout pigazing_cert.key -out pigazing_cert.pem
```

## Virtual Host Configuration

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
        SSLCertificateFile    /home/pi/pi-gazing/src/observatory_website/flask_server/pigazing_cert.pem
        SSLCertificateKeyFile /home/pi/pi-gazing/src/observatory_website/flask_server/pigazing_cert.key
        WSGIPassAuthorization On
        WSGIDaemonProcess pigazingapplication user=www-data group=www-data threads=5
        WSGIScriptAlias /api /home/pi/pi-gazing/src/observatory_website/flask_server/pigazing_application.wsgi
        <Directory /home/pi/pi-gazing>
                AllowOverride All
                WSGIProcessGroup pigazingapplication
                WSGIApplicationGroup %{GLOBAL}
                Require all granted
        </Directory>
</VirtualHost>
````

Set up a virtual environment and install the Pi Gazing server code into it:

```
virtualenv /home/pi/pi-gazing/virtualenv
source /home/pi/pi-gazing/virtualenv/bin/active
cd /home/pi/pi-gazing/src/pigazing_helpers
python setup.py
```

Configure the database (described elsewhere) and create the file store at
`/home/pi/pi-gazing/datadir/`. You may need to make this directory writable for
whatever user that is (e.g. `www-data`).

### WSGI Application

Create a WSGI script to run the application, save it as
`/home/pi/pi-gazing/src/observatory_website/flask_server/pigazing_application.wsgi`:

````python
# pigazing_application.wsgi
# Pi Gazing
# Dominic Ford

# Find path to this file
from os import path
www_path = path.split(path.abspath(__file__))[0]

# Activate python virtual environment with all the packages we need
activate_this = path.join(www_path,'../../../virtualenv/bin/activate_this.py')
execfile(activate_this, dict(__file__=activate_this))

import logging, sys
logging.basicConfig(stream=sys.stderr)


from pigazing_server import ObservationApp, admin_api, importer_api, query_api

# Configure and create database and server objects
file_store_path = '/home/pi/pi-gazing/datadir/db_filestore'
binary_path = '/home/pi/pi-gazing/src/imageProjection/bin'
pigazing_app = ObservationApp(file_store_path=file_store_path, binary_path=binary_path)

# Add routes
admin_api.add_routes(pigazing_app=pigazing_app)
importer_api.add_routes(pigazing_app=pigazing_app)
query_api.add_routes(pigazing_app=pigazing_app)

# Expose WSGI application as 'application'
application = pigazing_app.app
````

Check out the Pi Gazing project from git to get the camera website, or build it
locally. You'll need to install nodejs and bower at least, then run `bower
install` from within `pi-gazing/src/camera_website` to get the various
dependencies and libraries. Edit
`pi-gazing/src/camera_website/src/app/meteorpi-client.js` to set its base URL
to `/api/` rather than `http://localhost:12345`. Ensure that the
`pi-gazing/src/camera_website/src` is readable by whatever user is running the
web server, and either move or link it to an appropriate place. You want this
directory to be the wwwdir for your virtual host.

Once all this is done restart apache with `sudo apachectl restart` and
hopefully everything should be running.
