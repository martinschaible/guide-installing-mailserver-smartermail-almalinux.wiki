## Guide for installing a mail server with SmarterMail on AlmaLinux

:bangbang: **This guide isn't complete yet. I'm still working on it.**

:point_right: It makes sense to install the mail server exactly in the order of the articles.<br>

Table of contents:

:link: [Preparations](Preparations)<br>
:link: [Preparing the server](Preparing-the-server)<br>
:link: [Installation nftables](Installation-nftables)<br>

:link: [Installation certificates](Installation-certificates)<br>
:link: [Installation nginx](Installation-nginx)<br>
:link: [Configuration Proxy for SmarterMail](Configuration-Proxy-for-SmarterMail)<br>
:link: [Configuration Proxy for Rspamd](Configuration-Proxy-for-Rspamd)<br>

:link: [Installation SmarterMail](Installation-SmarterMail)<br>
:link: [Migration from Windows](migration-from-windows)<br>

:link: [Installation Rspamd](Installation-Rspamd)<br>
:link: [Enabling Rspamd in SmarterMail](Enabling-Rspamd-in-SmarterMail)<br>

:link: [Settings SmarterMail versus Rspamd](Settings-SmarterMail-versus-Rspamd)<br>
:link: [RBLs and URIBLs](RBLs-and-URIBLs)<br>

:link: [What to Backup](What-to-Backup)<br>
:link: [What to Monitor](What-to-Monitor)<br><br>

:point_right: For people who forget everything, I have provided a list of command line tools here:<br>
:link: [Cheat Sheet](Cheet-Sheet)<br><br>

:point_right: Maybe you want to remove SmarterMail or just update it. Here's how:<br>
:link: [Updating or Removing SmarterMail](updating-or-removing-smartermail)<br><br>

:point_right: Note: When I talk about **certificates**, I mean a purchased certificate. I cover everything with a **wildcard certificate**. It costs some money, but it makes my life easier. Of course, you could also use **Let's Encrypt**.

## Links
:link: [AlmaLinux Forum](https://forums.almalinux.org)<br>
:link: [SmarterTools Download SmarterMail](https://www.smartertools.com/smartermail/downloads)<br>
:link: [SmarterTools Knowledge Base SmarterMail](https://portal.smartertools.com/kb/c2/smartermail.aspx)<br>
:link: [SmarterTools Community](https://portal.smartertools.com/community/)<br>
:link: [Rspamd](https://www.rspamd.com)<br>
:link: [Rspamd on Discord](https://discord.com/channels/1305504251794952273/1417796340897026129)<br>