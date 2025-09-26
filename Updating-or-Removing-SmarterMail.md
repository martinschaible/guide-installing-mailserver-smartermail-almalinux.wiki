## Updating

It's very easy: the new version is simply installed over the existing installation.
It's done in just a few minutes:

```
cd /tmp
curl -O https://downloads.smartertools.com/smartermail/100.0.9399/smartermail_9399
chmod +x smartermail_9399
./smartermail_9399 install
```

Replace the build number **9399** with the current version, which you can find here:

[Download SmarterMail](https://www.smartertools.com/smartermail/downloads)

## Removing
You don't really want to remove SmarterMail. Perhaps there's a technical reason for doing so.
Go to the folder from which you installed SmarterMail. The installation script should be there.

Your heart rate might be rising now that you've already deleted the installation script. Good administrators keep their servers clean.
But don't worry. We'll simply [Download](https://www.smartertools.com/smartermail/downloads) the latest installation script and use it to uninstall.

```
cd /tmp
curl -O https://downloads.smartertools.com/smartermail/100.0.9399/smartermail_9399
chmod +x smartermail_9399
./smartermail_9399 uninstall
```

This is what the uninstallation message looks like:

```
------------------------------
OS: AlmaLinux 10.0 (Purple Lion)
Installer version: 100.0.9399.30566
------------------------------

Detected SmarterMail version 100.0.9392.29956 installed on this machine.
Stopping SmarterMail service
SmarterMail service stopped
Successfully removed SmarterMail files                                    
                                                                          
Removing SmarterMail files ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100%  
                                                                          
Removing Mail Service...
Removed SmarterMail service
Successfully uninstalled SmarterMail from this machine.

Note: The following dependencies, if installed, may not have been removed from your system:
- ClamAV
- curl
- Extra Packages for Enterprise Linux (EPEL) (on RHEL)
- Any webserver external to SmarterMail (e.g. Apache, Nginx, IIS)
```

## Leftovers after uninstallation
Fortunately, the installer of SmarterMail doesn't delete everything.

:thumbsup: Data and configuration files remain untouched.

These folders are affected:
* /var/lib/smartermail/Certificates
* /var/lib/smartermail/Domains
* /var/lib/smartermail/Logs
* /var/lib/smartermail/Quarantine
* /var/lib/smartermail/Spool

* /etc/smartermail/App_Data
* /etc/smartermail/Archived Data
* /etc/smartermail/Logs
* /etc/smartermail/SmartHostCaches
* /etc/smartermail/Stats

And these files:

* /etc/smartermail/administrators.xml
* /etc/smartermail/auth-tokens.sbin
* /etc/smartermail/avatarchache.txt
* /etc/smartermail/common-passwords.json
* /etc/smartermail/domains.json
* /etc/smartermail/events.json
* /etc/smartermail/greylist-filters.json
* /etc/smartermail/ids-blocks.json
* /etc/smartermail/ip-access.sbin
* /etc/smartermail/notifications.json
* /etc/smartermail/settings.json
* /etc/smartermail/SMVersions.xml

## Removing ClamAV
The SmarterMail installer installs ClamAV but doesn't remove it. Then we uninstall it ourselves:

```
dnf remove clamav clamav-update
```

Two folders remain, which must be removed manually:
```
rmdir dir1 /etc/clamd.d
rmdir dir1 /etc/clamd.scan
```

Did I mention that I don't like ClamAV anyway?