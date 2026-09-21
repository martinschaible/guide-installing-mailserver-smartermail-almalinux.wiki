## Installation

This raises the question of why **nginx** should be used instead of the included web server of SmarterMail.

:small_blue_diamond: No one has any real experience with **Kestrel**. This web server is part of **ASP.NET Core**.<br>
:small_blue_diamond: nginx is flexible, and customizations can be made without much headache.<br>
:small_blue_diamond: nginx can be easily monitored and protected by common application firewalls.<br>
:small_blue_diamond: If **Rspamd** is running on the same server, **nginx must be used anyway**. Rspamd also requires a proxy.<br>

Here we'll configure the basic nginx configuration, which has nothing to do with SmarterMail or Rspamd.

:point_right: The goal is a good and modern basic configuration.<br>

Let's start with installing nginx. It's super easy:

```
dnf install nginx
```

The service should start automatically at system startup:

```
systemctl enable nginx
```

## Configuration
Without measures, an **SSL test** will only result in a **B rating**. Old and weak **ciphers** must be avoided. Therefore, we provide nginx with a list of **current ciphers** and a **modern SSL configuration** with:

```
# intermediate configuration
ssl_protocols TLSv1.2 TLSv1.3;

ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:DHE-RSA-CHACHA20-POLY1305';

# Use the server’s cipher preference, not the client’s
ssl_prefer_server_ciphers on;

# The length of time a client can reuse session parameters
ssl_session_timeout 1h;
# Share the cache with all worker processes across cores;
ssl_session_cache shared:SSL:5m;

# Use a custom strong Diffie-Hellman for handshakes
# Taken from here: https://github.com/internetstandards/dhe_groups
ssl_dhparam /etc/ssl/certs/ffdhe4096.pem;

# Elliptic curve for ECDHE: Secure it with an elliptic curve algorithm:
# Good: secp384r1, secp256r1, x448, and x25519
# Phase out: secp224r1
# Insufficient: Other curve
ssl_ecdh_curve secp384r1;
```

We save this configuration as a file: `/etc/nginx/conf.d/ssl.conf`. nginx automatically reads this file upon startup.

We still need to generate the **Diffie-Hellman parameter**. But we can skip that step because the generated file isn't good enough. A test would generate this message:

>Web server supports insufficiently secure parameters for Diffie-Hellman key exchange.

I found a [source for downloading](https://github.com/internetstandards/dhe_groups) a suitable file. The `ffdhe4096.pem` file must be downloaded and copied to the `/etc/ssl/certs` folder.

## Directory structure for website configurations

We already know the folder `/etc/nginx/conf.d`. Typically, we store everything related to the nginx configuration here. This should be avoided because nginx has clear standards.

There are separate folders for the configuration of websites: The folder `etc/nginx/sites-available` stores the configuration files for each website. This is often referred to as a "server block." nginx **does not know this folder**, which is correct.

To make a website available, or enable it, create a symbolic link in the folder `etc/nginx/sites-available` that points to the server block's configuration file.

It's a bit odd that, unlike other distributions, AlmaLinux does not know the folder `etc/nginx/sites-available`. Therefore, we create the `/etc/nginx/conf.d/sites-available.conf` file with the following content:

```
# Load configuration files for any server blocks.
include /etc/nginx/sites-enabled/*.conf;
```

**This configuration is server-wide, so it applies to all websites.**

Finally, we start the service and check the status:
```
systemctl start nginx
systemctl status nginx
```

Now check whether the configuration is correct:
```
nginx -t
```

Another test lists the configuration as nginx reads it. Note the _capital T_:
```
nginx -T
```

This test checks the syntax of the configuration files, but nothing more.

## Default Website
The **default host** for the web server **without SSL** is enabled. nginx would redirect a visitor to the **first configured website**. I think we don't want that.

That's why we create a **server block** for the default site **with a certificate**.

First, we expand the server block for the non-SSL configuration. We want to redirect to thr SSL-protected page. To do this, we create the file `/etc/nginx/default.d/default.conf` with the following content:

```
    # Redirect all HTTP requests to HTTPS with a 301 Moved Permanently response.
    return 301 https://$host$request_uri;
```

Then we create the file `default.conf` in the folder `/etc/nginx/sites-available` and add this content to it:
```
server { 
    listen  443 ssl;
    listen  [::1]:443 ssl;

    http2 on;
    server_name _;

    ssl_certificate     /etc/ssl/certs/star.yourdomain.ch/star.netfusion.ch.bundle.crt;
    ssl_certificate_key /etc/ssl/certs/star.yourdomain.ch/star.netfusion.ch.key;

    #ssl_session_cache shared:SSL:1m;
    #ssl_session_timeout  10m;
    
    # Enable and verify OCSP stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    # Required for proper OCSP stapling verification (Root CA + Intermediate)
    ssl_trusted_certificate /etc/ssl/certs/star.netfusion.ch/star.netfusion.ch.ca-bundle;
    
    # Configure DNS resolver for OCSP 
    resolver 185.12.66.2 185.12.66.1 valid=60s;
    resolver_timeout 10s;

    # Enable HSTS (63072000 seconds = 2 Years)
    add_header Strict-Transport-Security "max-age=63072000" always;

    # Don't allow any robots
    # --------------------------------------------------------------------------
    location = /robots.txt {
        add_header  Content-Type  text/plain;
        return      200 "User-agent: *\nDisallow: /\n";
    }

    # Host related settings
    # --------------------------------------------------------------------------
    root    /usr/share/nginx/html;

}
```

However, nginx does not read files from this folder. We enable the file with a **symbolic link**:
```
mkdir /etc/nginx/sites-enabled
ln -s /etc/nginx/sites-available/default.conf /etc/nginx/sites-enabled/
```

Finally, we restart nginx:

```
systemctl restart nginx
```

**HSTS** and **OCSP stapling** are obviously not needed for this site. Actually, the entire default server isn't needed. For me, this host is also a honeypot for attackers. They like to attack the default server and run into the arms of the **application firewall** :bomb:.

## Tests
Using the default domain, we can perform some tests to ensure that nginx is well configured. This gives us the basis for the two proxies.

:small_blue_diamond: First, we test whether everything is OK with the certificate and the cyphers. To do this, we call the [SSL Server Test](https://www.ssllabs.com/ssltest/). An **A+ rating** must be possible.<br>

:small_blue_diamond: Now comes a rather tough test: [Test for modern Internet Standards](https://en.internet.nl) should pass nicely, with **80 percent** achievable. If the domain name is signed with DNSSEC, almost 100% should be possible.<br>

## Next
:loudspeaker: nginx is ready and we create a proxy for the **SmarterMail WebMail** and **Rspamd**:<br><br>
:link: [Configuration Proxy for SmarterMail](Configuration-Proxy-for-SmarterMail)<br>
:link: [Configuration Proxy for Rspamd](Configuration-Proxy-for-Rspamd)<br>

## Links
:link: [Pre-defined DHE groups](https://github.com/internetstandards/dhe_groups)<br>
:link: [Mapping OpenSSL Cipher Suite Names to RFC Names](https://wildwolf.name/mapping-openssl-cipher-suite-names-to-rfc-names/)<br>
:link: [moz://a SSL Configuration Generator](https://configurator.tlsref.org/#server=nginx&version=1.27.3&config=modern&openssl=4.0.1&hsts&guideline=6.0)<br>
:link: [Nginx Web Server / Directory Structure](https://wiki.debian.org/Nginx/DirectoryStructure)<br><br>

:link: [SmarterTools: Configure an Alternative Linux Web Server](https://portal.smartertools.com/kb/a3652/configure-an-alternative-linux-web-server-for-smartermail.aspx?KBSearchID=946437)<br>

:link: [SSL Server Test](https://www.ssllabs.com/ssltest/)<br>
:link: [Test for modern Internet Standards](https://en.internet.nl)<br>
