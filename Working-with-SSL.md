Enable the following modules in `httpd.conf`
```
LoadModule proxy_module libexec/apache2/mod_proxy.so
LoadModule proxy_connect_module libexec/apache2/mod_proxy_connect.so
LoadModule proxy_http_module libexec/apache2/mod_proxy_http.so
LoadModule proxy_wstunnel_module libexec/apache2/mod_proxy_wstunnel.so
LoadModule proxy_balancer_module libexec/apache2/mod_proxy_balancer.so
LoadModule ssl_module libexec/apache2/mod_ssl.so
LoadModule socache_shmcb_module libexec/apache2/mod_socache_shmcb.so
```

Enable custom SSL port
```
#
# When we also provide SSL we have to listen to the
# standard HTTP port (see above) and to the HTTPS port
#
Listen 443
Listen 5000
```
_We chose port 5000, but any port will do_

Setup vhost definition
```
<VirtualHost *:80>
    ServerName your-domain.com
    DocumentRoot "/path/to/your/webroot"

    <Directory "/path/to/your/webroot">
            Options Indexes FollowSymLinks
            AllowOverride All
            Require all granted
    </Directory>
</VirtualHost>

<VirtualHost *:443>
    ServerName your-domain.com
    DocumentRoot "/path/to/your/webroot"

    <Directory "/path/to/your/webroot">
            Options Indexes FollowSymLinks
            AllowOverride All
            Require all granted
    </Directory>

    SSLEngine on
    SSLCertificateFile /path/to/your/your-domain.com.crt
    SSLCertificateKeyFile /path/to/your/your-domain.com.key
</VirtualHost>

<VirtualHost *:5000>
    ServerName your-domain.com

    SSLEngine on
    SSLCertificateFile /path/to/your/your-domain.com.crt
    SSLCertificateKeyFile /path/to/your/your-domain.com.key

    RewriteEngine On
    RewriteCond %{REQUEST_URI}  ^/socket.io            [NC]
    RewriteCond %{QUERY_STRING} transport=websocket    [NC]
    RewriteRule /(.*)           ws://localhost:4000/$1 [P,L]

    ProxyPass        /socket.io http://localhost:4000/socket.io
    ProxyPassReverse /socket.io http://localhost:4000/socket.io

        <Proxy *>
                Order deny,allow
                Allow from all
        </Proxy>

        <Location />
                Order allow,deny
                Allow from all
        </Location>

        Header set Access-Control-Allow-Origin "https://your-domain.com"
</VirtualHost>
~
```

# Todo
- explain port 4000 (currently hardcoded in Mimoto)