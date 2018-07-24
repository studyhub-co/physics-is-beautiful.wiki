For the app to work properly, we need to enable [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS). Here is the change that needs to be made:

Step 1: Add these lines to both VirtualHosts in `/etc/httpd/conf.d/wsgi.conf`.

    Header set Access-Control-Allow-Origin "*"
    Header always unset X-Frame-Options

Step 2: Restart Apache


    $ sudo apachectl restart