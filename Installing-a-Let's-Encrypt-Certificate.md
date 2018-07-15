First, connect to the server.

## Make a new certificate

If certbot is not installed, run the following.

    $ cd /opt
    $ git clone https://github.com/certbot/certbot.git
    $ cd /opt/certbot
    $ ./certbot-auto -debug

You may need to add `--no-bootstrap` to the previous command.

Generate the certificate.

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

Remember to start your server again if you stopped it using the following.

    $ sudo apachectl start

## Renew a certificate

Go to /opt/certbot and then run the following.

    $ ./certbot-auto renew

If you get a message saying, "Cert not due for renewal," then you do not need renew your certificate yet. However, if you want to renew it anyway, run the following. 

    $ ./certbot-auto renew --force-renew

## Add certificate to Apache configuration file

## Auto-renew certificate using Cron
