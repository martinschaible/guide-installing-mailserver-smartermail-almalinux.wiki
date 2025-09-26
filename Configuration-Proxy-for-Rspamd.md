We need a configuration file for a reverse proxy. I created the file partially by using content from the example of the [Rspamd Documentation](https://rspamd.com/doc/quickstart.html#setting-up-the-webui).
 
Create the file `/etc/nginx/conf.d/RspamdProxy.conf`. Add the content below and replace the value _rspamd.netfusion.ch_ with your domain:

```
server {
    add_header Strict-Transport-Security "max-age=31536000; includeSubdomains";
    add_header X-Content-Type-Options nosniff;
    add_header X-Frame-Options SAMEORIGIN;
    add_header X-XSS-Protection "1; mode=block";

    server_name rspamd.mydomain.ch;
    
    location / {
        root /usr/share/rspamd/www/;
        try_files $uri @proxy;
    }

    location @proxy {
        proxy_pass  http://127.0.0.1:11334;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/rspamd.netfusion.ch/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/rspamd.netfusion.ch/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    if ($host = rspamd.mydomain.ch) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80;
        
    server_name rspamd.netfusion.ch;
    return 404; # managed by Certbot
}
```

We also need to create the directory for the log file:
```
mkdir /var/log/nginx/rspamd.mydomain.ch
```

Start nginx now:
```
systemctl start nginx
```

## Next
:loudspeaker: The two proxies are created. We can now install the products. Let's start with **SmarterMail**:<br><br>
:link: [Installation SmarterMail](Installation-SmarterMail)<br>

## Links:
:link: [Rspamd Documentation](https://docs.rspamd.com)
