First, connect to the server via SSH. On AWS we currently have an Amazon Linux 2 server with python 3.4 running Apache. 

## Install Certbot

If certbot is not installed, run the following.

    $ cd /opt
    $ git clone https://github.com/certbot/certbot.git
    $ cd /opt/certbot
    $ ./certbot-auto -debug

You may need to add `--no-bootstrap` to the previous command.

## Make a new certificate

Run the following.

    $ ./certbot-auto certonly

When given this prompt:
> How would you like to authenticate with the ACME CA?
> - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
> 1: Spin up a temporary webserver (standalone)
> 
> 2: Place files in webroot directory (webroot)

Choose option 1 (it works the cleanest).

If it complains that port 80 is already being used (which it is), run the following.

    $ sudo apachectl stop

Then, re-run certbot-auto.

If the certificate was generated successfully, you should see four `.pem` files when you run the following command.

    $ ls /etc/letsencrypt/live/physicsisbeautiful.com

Remember to start your server again if you stopped it.

    $ sudo apachectl start

## Renew a certificate

Go to /opt/certbot and then run the following.

    $ ./certbot-auto renew

If you get a message saying, "Cert not due for renewal," then you do not need to renew your certificate yet. However, if you want to renew it anyway, run the following. 

    $ ./certbot-auto renew --force-renew

## Add certificate to Apache configuration file

You will need to edit `/etc/httpd/conf.d/wsgi.conf`.

There should be an existing `<VirtualHost *:80>` block. Replace it with the following. This redirects users from the HTTP version of the site to the HTTPS version.

    <VirtualHost *:80>

    ServerName physicsisbeautiful.com
    ServerAlias www.physicsisbeautiful.com
     
    # Redirect people from http to https automatically
    RewriteEngine On
    RewriteCond %{SERVER_PORT} !^443$
    RewriteRule ^(.*)$ https://%{HTTP_HOST}$1 [R=302,L]
    
    </VirtualHost>

If you want to decrease the page load time, you may change R=302 to R=301, but note that this will stay cached in a user's browser forever. 

Now, we need to set up the HTTPS VirtualHost (on port 443). This should consist of the same code that was in the _original_ VirtualHost, but it will include SSLEngine. Add the following code below the VirtualHost that you just edited.

    <VirtualHost *:443>

    # These are the lines we are adding

    ServerName physicsisbeautiful.com
    ServerAlias www.physicsisbeautiful.com

    SSLEngine  on
    SSLCertificateFile /etc/letsencrypt/live/physicsisbeautiful.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/physicsisbeautiful.com/privkey.pem

    # The rest came from the original VirtualHost. Don't change any of it!

    Alias /media/ /opt/python/current/app/media/
    <Directory /opt/python/current/app/media/>
    Order allow,deny
    Allow from all
    </Directory>
    Alias /static/ /opt/python/current/app/collectedstatic/
    <Directory /opt/python/current/app/collectedstatic/>
    Order allow,deny
    Allow from all
    </Directory>


    WSGIScriptAlias / /opt/python/current/app/pib/wsgi.py


    <Directory /opt/python/current/app/>
      Require all granted
    </Directory>

    WSGIDaemonProcess wsgi processes=1 threads=15 display-name=%{GROUP} \
      python-path=/opt/python/current/app:/opt/python/run/venv/lib64/python3.4/site-packages:/opt/python/run/venv/lib/python3.4/site-packages user=wsgi group=wsgi \
      home=/opt/python/current/app
    WSGIProcessGroup wsgi
    </VirtualHost>

Then, restart the server to apply your changes.

    $ sudo apachectl restart

If you get an error saying that the certificate file was not found, double-check that the path exists. Make sure you restart Apache as a superuser, or it may not be able to find the certificate.

## Auto-renew certificate using Cron

Edit the root crontab using the following.

    $ sudo su
    $ crontab -e

Add this line to the crontab file:

    0 2 */15 * * /opt/certbot/certbot-auto renew --force-renew >/dev/null 2>&1

This will run the renew script bi-weekly at 2:00 AM and discard any output. Namely, it will run at the following times:


* 2018-07-30 02:00:00 UTC
* 2018-08-15 02:00:00 UTC
* 2018-08-30 02:00:00 UTC
* 2018-09-15 02:00:00 UTC
* 2018-09-30 02:00:00 UTC
* ...

