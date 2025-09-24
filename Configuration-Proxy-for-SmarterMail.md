## Proxy with nginx
The proxy configuration from SmarterTools works nicely and is complete. I tweaked a few minor details:
* The path to the certificates
* The path to the web server logs.
* Exclude Bots and crawlers.
* I've adjusted the order as we do in other projects. However, this is purely cosmetic.

:boom: We never ever add stuff directly in the file `/etc/nginx/nginx.conf`. There is a much cooler way to add stuff to the nginx configuration.<br>

```
server { 
	listen 80; 
	listen 443 ssl; 

    http2 on;
	server_name webmail.mydomain.ch, autodiscover.mydomain.ch;

	access_log /var/log/nginx/domains/webmail.mydomain.ch/access.log; 
	error_log /var/log/nginx/domains/webmail.mydomain.ch/error.log; 

    ssl_certificate     /etc/ssl/certs/mydomain.ch/mydomain.ch.bundle.crt;
    ssl_certificate_key /etc/ssl/certs/mydomain.ch/mydomain.ch.key;

	# Proxy settings 
	location / { 
		proxy_pass http://localhost:17017;
		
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

We save this configuration in a file in the folder `/etc/nginx/sites-enabled`. I like to use the website address, for example, `webmail.mydomain.ch`.

However, nginx cannot read files from this folder. We enable the file with a symbolic link:

```
mkdir /etc/nginx/sites-available
mkdir /etc/nginx/sites-enabled
ln -s /etc/nginx/sites-available/webmail.mydomain.ch.conf /etc/nginx/sites-enabled/
```

We also need to create the directory for the **log files**:
```
mkdir /var/log/nginx/webmail.mydomain.ch
mkdir /var/log/nginx/domains/webmail.mydomain.ch
```

I'm creating the folder `domains` folder because that's how our **DirectAdmin control panel** does it, and I like to use the same structure.

## Avoid certificate chain errors with nginx

To avoid a **certificate chain** error, the certificate must be merged with the **bundle file**:

```
cat mydomain.ch.crt mydomain.ch.ca-bundle >> mydomain.ch.bundle.crt
```

This can, of course, also be done with an editor, which avoids the following problem: The **cat** command doesn't insert a line break between the two files.

The generated file must be opened with an editor, and a line break must be inserted at the correct location:

The line
```
-----END CERTIFICATE----------BEGIN CERTIFICATE-----
```

becomes:

```
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
```

This file is used instead of the certificate file and is entered into the host's configuration file as follows:

```
server {
    ssl_certificate     /etc/ssl/certs/mydomain.ch/mydomain.ch.bundle.crt;
    ssl_certificate_key /etc/ssl/certs/mydomain.ch/mydomain.ch.key;
}
```

## Next
:loudspeaker: We create a second proxy **Rspamd**:<br><br>
:link: [Configuration Proxy for Rspamd](Configuration-Proxy-for-Rspamd)<br>

## Links
:link: [SmarterTools: Configure an Alternative Linux Web Server](https://portal.smartertools.com/kb/a3652/configure-an-alternative-linux-web-server-for-smartermail.aspx?KBSearchID=946437)<br>
:link: [How to install an SSL certificate on a NGINX server](https://www.ssls.com/knowledgebase/how-to-install-an-ssl-certificate-on-a-nginx-server/)<br>

:link: [Test for modern Internet Standards](https://en.internet.nl)<br>
:link: [SSL Server Test](https://www.ssllabs.com/ssltest/)<br>
