## Proxy with nginx
The proxy configuration from SmarterTools works nicely and is complete. I tweaked a few details:<br>
:small_orange_diamond: The web server listens on a specific IP address. Get the details on this page: [Preparations](Preparations#ip-address)<br>
:small_orange_diamond: Proper redirection from http to https.<br>
:small_orange_diamond: The path to the certificates.<br>
:small_orange_diamond: The path to the web server logs.<br>
:small_orange_diamond: Exclude Bots and crawlers.<br>
:small_orange_diamond: I've adjusted the order as we do in other projects. However, this is purely cosmetic.<br>

This is the server block. You need to adjust the following entries:<br>
:small_blue_diamond: IP addresses.<br>
:small_blue_diamond: Server name.<br>
:small_blue_diamond: Certificate name.<br>
:small_blue_diamond: Log file name.<br>
:small_blue_diamond: Folder name for the certificate.<br>
:small_blue_diamond: Folder name for the log files.<br>

:boom: Is **IPv6 support** really necessary for the **webmail**? No, not really. You can remove those two lines without any disadvantages.

```
server {
    listen  <IP-AddressIPv4>:80; 
    listen  [<IP-AddressIPv6>]:80;
    server_name	webmail.mydomain.ch;

    # Redirect all HTTP requests to HTTPS with a 301 Moved Permanently response.
    return 301 https://$host$request_uri;
}

server { 
    listen  <IP-AddressIPv4>:443 ssl; 
    listen  [<IP-AddressIPv6>]:443 ssl;

    http2 on;
    server_name webmail.mydomain.ch, autodiscover.mydomain.ch;

    access_log          /var/log/nginx/domains/webmail.mydomain.ch/access.log; 
    error_log           /var/log/nginx/domains/webmail.mydomain.ch/error.log; 

    # Provide the full certificate chain to clients (Certificate + Intermediate)
    ssl_certificate     /etc/ssl/certs/mydomain.ch/star.mydomain.ch.bundle.crt;
    ssl_certificate_key /etc/ssl/certs/mydomain.ch/star.mydomain.ch.key;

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

    # SmarterMail related settings
    # --------------------------------------------------------------------------
    location / { 
        proxy_pass http://127.0.0.1:17017;
	
        proxy_set_header Connection ""; 
        proxy_set_header Host $host; 
        proxy_set_header X-Real-IP $remote_addr; 
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; 
        proxy_set_header X-Forwarded-Proto $scheme; 
        proxy_set_header X-Forwarded-Host $host;
        # X-Forwarded-Prefix is not typically used in NGINX and might need custom handling 

        # Proxy settings for WebSockets
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";

        # Buffer settings 
        proxy_buffer_size 4096k; 
        proxy_buffers 8 4096k; 
        proxy_busy_buffers_size 4096k; 

        # Timeouts 
        proxy_connect_timeout 1200s; 
        proxy_send_timeout 1200s; 
        proxy_read_timeout 1200s; 

        # SSL Offloading 
        proxy_ssl_server_name on; 
        proxy_ssl_protocols TLSv1.2 TLSv1.3; 
    }
}
```
:boom: We never ever add stuff directly in the file `/etc/nginx/nginx.conf`.<br>
There is a much better way to add stuff to the nginx configuration.<br>

We save this configuration in a file in the folder `/etc/nginx/sites-available`.<br>
:point_right: I usually use the domain name as the file name, for example, `webmail.mydomain.ch.conf`.

However, nginx cannot read files from this folder. We enable the file with a **symbolic link**:

```
mkdir /etc/nginx/sites-available
mkdir /etc/nginx/sites-enabled
ln -s /etc/nginx/sites-available/webmail.mydomain.ch.conf /etc/nginx/sites-enabled/
```

We also need to create the directory for the **log files**:
```
mkdir /var/log/nginx/domains/webmail.mydomain.ch
```

I'm creating the folder `domains` folder because that's how our **DirectAdmin control panel** does it, and I like to use the same structure.

## Avoid certificate chain errors with nginx

To avoid a **certificate chain** error, the certificate must be merged with the **intermediate and root Certificate**:

```
cat star.mydomain.ch.crt star.mydomain.ch.ca-bundle >> star.mydomain.ch.bundle.crt
```

The cat command is nice, but it doesn't insert a new line between the two certificates.

That's why I prefer to use an editor.

:white_check_mark: Copy the certificate into a new file, `star.mydomain.ch.bundle.crt`.<br>
:white_check_mark: Open it with the editor and paste the contents of the **intermediate and root Certificate** at the end of the file.<br>
:white_check_mark: Make sure you insert a line break. It should then look like this:<br>

```
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
```

This file is used instead of the certificate file and is entered into the host's configuration file as follows:

```
server {
    ssl_certificate     /etc/ssl/certs/mydomain.ch/star.mydomain.ch.bundle.crt;
    ssl_certificate_key /etc/ssl/certs/mydomain.ch/star.mydomain.ch.key;
}
```

If Rspamd is *not installed on the same server* as SmarterMail, the nginx configuration is complete.

We'll test the configuration, but we won't start **nginx** yet.

## Configuration tests
We check if the configuration of nginx is correct:

```
nginx -t
```


## Next
:loudspeaker: **Rspamd** also requires a proxy:<br><br>
:link: [Configuration Proxy for Rspamd](Configuration-Proxy-for-Rspamd)<br>

## Links
:link: [SmarterTools: Configure an Alternative Linux Web Server](https://portal.smartertools.com/kb/a3652/configure-an-alternative-linux-web-server-for-smartermail.aspx?KBSearchID=946437)<br>
:link: [How to install an SSL certificate on a NGINX server](https://www.ssls.com/knowledgebase/how-to-install-an-ssl-certificate-on-a-nginx-server/)<br>
