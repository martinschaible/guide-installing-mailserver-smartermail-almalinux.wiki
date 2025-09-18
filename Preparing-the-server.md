I assume you've already installed an **AlmaLinux 10** image on a VM from your provider. So your server is ready for the first steps.

My mail server runs with four cores and 8 GB of RAM, which is good enough for SmarterMail and Rspamd. I completely misjudged Rspamd: its resource consumption is incredibly low.

:boom: I don't store the email domain data on the hard drive, but rather on an attached volume. This allows me to easily resize it as needed while still keeping costs under control.

## Final configuration of AlmaLinux

### Set timezone

Let's check the time zone:
```
timedatectl
```

For me, this should be set to *Europe/Zurich* or *Europe/Berlin*. If this isn't the case, we'll change the time zone as follows:
```
timedatectl set-timezone Europe/Zurich
```

### Set hostname
Maybe it is necessary to replace the hostname:
```
hostnamectl set-hostname servername.mydomain.ch
```

Use the following command to check whether the hostname was correctly adopted:
```
hostnamectl status
```

### Set email address of user root

The file `/etc/aliases` must be edited: In the last line, the remark must be removed and the administrator's email address must be entered:
```
# Person who should get root's mail
root:		technik@mydomain.ch
```

## Installing tools and dependencies

### Midnight Commander
I'm not against the command line. After all, we work with Linux here. But **Midnight Commander** does make everyday life easier. That's why I always install it:
```
dnf install mc
```

### Cockpit
This cool administration tool offers a little convenience for some tasks via the WebUI. It's worth installing Cockpit.

Installing Cockpit is very easy:
```
dnf install cockpit
```

The Cockpit service should start automatically when the system starts:
```
systemctl enable cockpit.socket
```

To allow the administrator to log in, this must be allowed in the file `/etc/cockpit/disallowed-users`.
Activate **root** by removing the comment character:

```
# List of users which are not allowed to login to Cockpit
root
```

Zum Schluss muss noch ein gültiges Zertifikat in den Ordner `/etc/cockpit/ws-certs.d` kopiert werden.

Nun starten wir den Dienst starten und prüfen ihn gleich:

```
systemctl start cockpit
systemctl status cockpit
```

The website should now be accessible at `https://<hostname>:9090`.

I install these nice tools on each server:
* **Fastfetch** displays basic system information in a nice format.
* **Htop** displays a dynamic overview of running processes and used system resources.
*  **Tar** isn't actually preinstalled on AlmaLinux.

```
dnf install fastfetch htop tar
```

### EPEL Repository
The EPEL repository is required for installing additional packages and software. EPEL belongs on every server anyway:

```
dnf install epel-release
dnf config-manager --enable epel
```

The CodeReady Builder (CRB) repository still needs to be deployed:

```
/usr/bin/crb enable
```

Now let’s check if the repositories are really available:

```
dnf repolist
```

Finally, it’s time to update the system. After the update, the downloaded software packages can be deleted from the cache. This saves a bit of storage space.

```
dnf update
dnf clean all
```

### Rules for nftables
If you use **nftables** as a firewall, you can use these rules:

```
# Allow http and https requests
# ------------------------------------------------------------------------------
tcp dport {http, https} ct state new accept comment "Allow inbound TCP traffic for websites"

# Allow Access to Mail Services
# ------------------------------------------------------------------------------
tcp dport {smtp, 465, 587} accept comment "Allow inbound TCP traffic for EMail - SMTP"
tcp dport {imap, imaps} accept comment "Allow inbound TCP traffic for EMail - IMAP"
tcp dport {pop3, pop3s} accept comment "Allow inbound TCP traffic for EMail - POP3"
```

### What's missing?
Now it's time to install the following:
- Backup
- Firewall
- Monitoring client
- Application Firewall client

I'll leave these things up to you.

Now we continue with this: We install and configure nginx:<br>
:link: [Installation nginx](Installation-nginx)<br>

## Links
:link: [Midnight Commander](http://midnight-commander.org)<br>
:link: [htop](https://wiki.ubuntuusers.de/htop/)<br>

:link: [EPEL Release](https://docs.fedoraproject.org/en-US/epel/)<br>
