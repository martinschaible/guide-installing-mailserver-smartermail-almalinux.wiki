## Installing dependencies

:point_right: Remember that the [EPEL repository](Preparing-the-server#epel-repository) must be installed beforehand.

SmarterMail, or .NET, requires **libicu**, a library for **International Components for Unicode**:

```
dnf install libicu
```

## Installation
The installation isn't rocket science at all. Go to the [Download page at SmarterTools](https://downloads.smartertools.com/smartermail/downloads).
There you will find the three basic installation steps. The current build number is important, e.g., 9399. 

Before you start the installation, change to the `/tmp` folder. Curl downloads the installation script, which is then made executable. Then the installation begins:

```
cd /tmp
curl -O https://downloads.smartertools.com/smartermail/100.0.9399/smartermail_9399
chmod +x smartermail_9399
sudo ./smartermail_9399 install
```

SmarterTools did a really good job with a nice looking text-based installation script.
We answer the question "Do you want to use the built-in SmarterMail web server?" with **No** (down arrow key).

ClamAV is like chlamydia: The stuff is just there. SmarterMail installs ClamAV without asking. I don't think that's so great.

Here are the feedbacks from the installation:

```
------------------------------
OS: AlmaLinux 10.0 (Purple Lion)
Installer version: 100.0.9399.30566
------------------------------

Selected build: 100.0.9399.30566
Downloading SmarterMail and prerequisites
                                                                                                                                   
Downloading SmarterMail ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 00:00:00   103.8 MiB                  
Downloading Message Sniffer Antispam ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 00:00:00   487.3 KiB                  
Downloading Cyren Premium Antispam ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 00:00:00   4.0 MiB                    
Downloading Cyren Zero-hour Outbreak Detection ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 00:00:00   6.8 MiB                    
                                                                                                                                   
Finished downloading files: Success
Downloaded SmarterMail 100.0.9399.30566
Port 80 or 443 is in use, using port 17017 instead.
Successfully extracted SmarterMail files                                                 
                                                                                         
Extracting into /opt/smartermail ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 00:00:00  
                                                                                         
Extracted SmarterMail to /opt/smartermail
Skipping web server configuration
Configuring MailService permissions...
Configuring Cyren permissions...
Configuring MessageSniffer permissions...
Opening default mail ports...
Ensuring Extra Packages for Enterprise Linux (EPEL) is installed...
Installing ClamAV...   
Editing /etc/clamd.d/scan.conf...
Updating ClamAV by running freshclam... (This may take some time)
Configuring SmarterMail as a systemd Service...
Starting SmarterMail Service... 
Starting ClamAV service...

SmarterMail is now running.
Installation complete!
```

## Communication Check
SmarterMail listens on port **17017**. The proxy then uses this port with nginx.

Let’s quickly check whether WebMail is working.

```
curl 127.0.0.1:17017
```

Tons of HTML stuff now scrolls through. That's a good thing!

:boom: The SmarterMail service should now be stopped immediately. WebMail is not yet accessible, and an unconfigured mail server should not be active.

```
systemctl stop smartermail
```

## Final Steps
If you have a suitable configuration from the production server, you could copy these two files:

:floppy_disk: /etc/smartermail/administrators.json<br>
:floppy_disk: /etc/smartermail/settings.json

This has the advantage that the next time you start the SmarterMail service, a **suitable configuration** and an **administrator** account will be available.


### Disabling or removing ClamAV
:point_right: You can disable **ClamAV** in WebMail later.

Guess how much RAM ClamAV requires? It uses up **1.3 GB** of RAM. In comparison, SmarterMail and Rspamd use just around 200 MB.

If you find ClamAV pretty crappy, you can simply uninstall it:

```
dnf remove clamav clamav-freshclam
```

Two folders remain, which must be removed manually:
```
rmdir dir1 /etc/clamd.d
rmdir dir1 /etc/clamd.scan
```

:bomb: **Yippie-Ka-Yeah, Motherfucker**

## Next
:loudspeaker: The installation and configuration phase is over. Now comes the final act: the **data transfer** from the old server:<br><br>
:link: [Migration from Windows](migration-from-windows)<br>

## Links
:link: [Wikipedia: International Components for Unicode](https://en.wikipedia.org/wiki/International_Components_for_Unicode)<br>
:link: [SmarterMail Help: Installation and Upgrade (Linux)](https://help.smartertools.com/SmarterMail/Current/Topics/Installation/Installation-Linux)<br>
