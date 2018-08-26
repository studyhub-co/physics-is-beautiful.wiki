Add the following VirtualHost:

http://physicsisbeautiful.com -> https://www.physicsisbeautiful.com

    <VirtualHost *:80>
    ServerName physicsisbeautiful.com
    Redirect / https://www.physicsisbeautiful.com/
    </VirtualHost>

https://physicsisbeautiful.com -> https://www.physicsisbeautiful.com

    <VirtualHost *:443>
    ServerName physicsisbeautiful.com
    SSLEngine  on
    SSLCertificateFile /etc/letsencrypt/live/physicsisbeautiful.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/physicsisbeautiful.com/privkey.pem
    
    Redirect / https://www.physicsisbeautiful.com/
    
    </VirtualHost>
