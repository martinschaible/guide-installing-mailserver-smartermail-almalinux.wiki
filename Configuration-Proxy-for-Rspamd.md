We need a configuration file for a reverse proxy. I created the file partially by using content from the example of the [Rspamd Documentation](https://rspamd.com/doc/quickstart.html#setting-up-the-webui).
 
This is the server block. You need to adjust the following entries:<br>
:small_blue_diamond: IP address.<br>
:small_blue_diamond: Server name.<br>
:small_blue_diamond: Certificate name.<br>
:small_blue_diamond: Log file name.<br>
:small_blue_diamond: Folder name for the certificate.<br>
:small_blue_diamond: Folder name for the log files.<br>

:boom: Is **IPv6 support** really necessary for the **Web Interface**? No, not really. You can remove those two lines without any disadvantages.<br>
:boom: It's important to note that **Rspamd** needs the proxy not only for **Web Interface**?, but also for **general communication**. Rspamd won't work without a proxy at all.<br>

```
server {
    listen  <IP-AddressIPv4>:80;
    listen  [<IP-AddressIPv6>]:80;
    server_name	rspamd.mydomain.ch;

    # Redirect all HTTP requests to HTTPS with a 301 Moved Permanently response.
    return 301 https://$host$request_uri;
}

server { 
    listen  <IP-AddressIPv4> ssl;
    listen  [<IP-AddressIPv6>]:443 ssl;

    http2 on;
    server_name rspamd.mydomain.ch;

    access_log          /var/log/nginx/domains/rspamd.mydomain.ch/access.log; 
    error_log           /var/log/nginx/domains/rspamd.mydomain.ch/error.log; 

    # Provide the full certificate chain to clients (Certificate + Intermediate)
    ssl_certificate     /etc/ssl/certs/star.mydomain.ch/star.mydomain.ch.bundle.crt;
    ssl_certificate_key /etc/ssl/certs/star.mydomain.ch/star.mydomain.ch.key;

    # Enable and verify OCSP stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    # Required for proper OCSP stapling verification (Root CA + Intermediate)
    ssl_trusted_certificate /etc/ssl/certs/star.mydomain.ch/star.mydomain.ch.bundle.crt;
    
    # Configure DNS resolver for OCSP 
    resolver 185.12.66.2 185.12.66.1 valid=60s;
    resolver_timeout 10s;

    # Enable HSTS (63072000 seconds = 2 Years)
    add_header Strict-Transport-Security "max-age=63072000" always;

    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";

    # Don't allow any robots
    # --------------------------------------------------------------------------
    location = /robots.txt {
        add_header  Content-Type  text/plain;
        return      200 "User-agent: *\nDisallow: /\n";
    }

    # Rspamd related settings
    # --------------------------------------------------------------------------
    location / {
        root /usr/share/rspamd/www/;
        try_files $uri @proxy;
    }

    location @proxy {
        proxy_pass http://127.0.0.1:11334;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

:point_right: The configuration is very similar to the proxy configuration for SmarterMail, which makes life a little easier for us.

We save this configuration in a file in the folder `/etc/nginx/sites-available`.<br>
:point_right: I usually use the domain name as the file name, for example, `rspamd.mydomain.ch.conf`.

However, nginx cannot read files from this folder. We enable the file with a **symbolic link**:

```
mkdir /etc/nginx/sites-available
mkdir /etc/nginx/sites-enabled
ln -s /etc/nginx/sites-available/rspamd.mydomain.ch.conf /etc/nginx/sites-enabled/
```

We also need to create the directory for the **log files**:

```
mkdir /var/log/nginx/domains/rspamd.mydomain.ch
```

If rspamd is not installed on the same server as SmarterMail, you should definitely follow [these instructions](https://github.com/martinschaible/guide-installing-mailserver-smartermail-almalinux/wiki/Configuration-Proxy-for-SmarterMail#avoid-certificate-chain-errors-with-nginx).

## Configuration tests

Start nginx now:
```
systemctl start nginx
```

## Next
:loudspeaker: The two proxies are created. We can now install the products. Let's start with **SmarterMail**:<br><br>
:link: [Installation SmarterMail](Installation-SmarterMail)<br>

## Links:
:link: [Rspamd Documentation](https://docs.rspamd.com)
