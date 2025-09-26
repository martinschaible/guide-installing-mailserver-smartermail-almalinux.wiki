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
:file_folder: /var/lib/smartermail/Certificates<br>
:file_folder: /var/lib/smartermail/Domains<br>
:file_folder: /var/lib/smartermail/Logs<br>
:file_folder: /var/lib/smartermail/Quarantine<br>
:file_folder: /var/lib/smartermail/Spool<br>
:file_folder: /etc/smartermail/App_Data<br>
:file_folder: /etc/smartermail/Archived Data<br>
:file_folder: /etc/smartermail/Logs<br>
:file_folder: /etc/smartermail/SmartHostCaches<br>
:file_folder: /etc/smartermail/Stats<br>

And these files:

:file_folder: /etc/smartermail/administrators.xml<br>
:file_folder: /etc/smartermail/auth-tokens.sbin<br>
:file_folder: /etc/smartermail/avatarchache.txt<br>
:file_folder: /etc/smartermail/common-passwords.json<br>
:file_folder: /etc/smartermail/domains.json<br>
:file_folder: /etc/smartermail/events.json<br>
:file_folder: /etc/smartermail/greylist-filters.json<br>
:file_folder: /etc/smartermail/ids-blocks.json<br>
:file_folder: /etc/smartermail/ip-access.sbin<br>
:file_folder: /etc/smartermail/notifications.json<br>
:file_folder: /etc/smartermail/settings.json<br>
:file_folder: /etc/smartermail/SMVersions.xml<br>

It's really reassuring that the uninstaller deletes absolutely no data or configurations :relaxed:<br>

## Removing ClamAV
The SmarterMail installer installs **ClamAV** but doesn't remove it. Then we uninstall it ourselves:

```
dnf remove clamav clamav-freshclam
```

Two folders remain, which must be removed manually:
```
rmdir dir1 /etc/clamd.d
rmdir dir1 /etc/clamd.scan
```

Did I mention that I don't like ClamAV anyway?