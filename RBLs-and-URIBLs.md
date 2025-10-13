:pushpin: This page is under construction and we are still testing. The information may be incorrect and incomplete.


## Configuration RBLs

It is noteworthy that the blocklists are failing more and more and are slowly no longer as relevant for spam checking as they once were.

I like the idea of having SmarterMail check blocklists instead of Rspamd. Managing blocklists in SmarterMail is super easy and saves you from fiddling with config files.


**RBLs installed by Rspamd**
Spamhaus
Mailspike
Senderscore
Senderscore Reputation
SEM
SEM IPv6
DNSWL
Virusfree
BlocklistDE
DNSWL_DWL
RSPAMD
MSBL_EBL
SURB Multi
SURBL_HashBl
URIBL
DBL
SEM Uribl
SEM URIBL fresh

**RBLs installed by SmarterMail**

| Name        | Host | IP Address | Weight | URL |
|-------------|------|------------|--------|-----|
| Backscatter | ips.backscatterer.org | 127.0.0.2  | 4 (5) | https://www.backscatterer.org |
| Barracuda   | b.barracudacentral.org | 127.0.0.2  | 5  | https://www.barracudacentral.org |
| Hostkarma   | hostkarma.junkemailfilter.com | 127.0.0.1<br>127.0.0.2<br>127.0.0.3<br>127.0.0.4<br>127.0.0.5 | -2<br>5<br>2 (5)<br>5<br>0 |http://wiki.ctyme.com/index.php/Spam_DNS_Lists |
| SEM - Black | bl.spameatingmonkey.net | 127.0.0.2 | 10 | https://spameatingmonkey.com |
| SpamCop | bl.spamcop.net | 127.0.0.2 | 5 |https://www.spamcop.net |
| Spamhaus | zen.spamhaus.org | 127.0.0.2<br>127.0.0.3<br>127.0.0.4<br>127.0.0.5<br>127.0.0.6<br>127.0.0.7<br>127.0.0.10<br>127.0.0.11<br>127.255.255.252<br>127.255.255.254<br>127.255.255.255 | 10<br>10<br>15<br>15<br>15<br>15<br>10<br>10<br>0<br>0<br>0 | https://www.spamhaus.org |
| Surriel | psbl.surriel.com | 127.0.0.2 | 10 | https://psbl.org |
| Truncate | truncate.gbudb.net | 127.0.0.2 | 5 | http://gbudb.com/truncate/index.jsp |
| UCEProtect Level 1 | dnsbl-1.uceprotect.net | * | 4 (5)  | https://www.uceprotect.net |
| UCEProtect Level 2 | dnsbl-2.uceprotect.net | * | 5 (10) | https://www.uceprotect.net  |

**Additional RBLs**

| Name        | Host | IP Address | Weight |  URL |
|-------------|------|------------|--------|-----|
| |  | 127.0.0.2 | 5 |  |
| |  | 127.0.0.2 | 5 |  |
| |  | 127.0.0.2 | 5 |  |
| |  | 127.0.0.2 | 5 |  |
| SpamRats All | all.spamrats.com | 127.0.0.2 | 5 | - | https://spamrats.com |
| SURBL Combined | multi.surbl.org | 127.0.0.2 | 5 | - | https://www.surbl.org |
| SWINOG | dnsrbl.swinog.ch | 127.0.0.3 | 5 | - | https://antispam.imp.ch |

## Configuration URIBLs

| Name        | Host | IP Address | Weight | URL |
|-------------|------|------------|--------|-----|
| SEM-URI | uribl.spameatingmonkey.net | 127.0.0.2 | 2 (5) - 10 (15) | | https://spameatingmonkey.com |
| URIBL Black | multi.uribl.com | 127.0.0.2<br>127.0.0.4<br>127.0.0.8 | 15<br>5<br>10 | |


## Next
:loudspeaker: We still have two important little things to do:<br><br>
:link: [What to Backup](What-to-Backup)<br>
:link: [What to Monitor](What-to-Monitor)<br>

### Links
:link: [Blacklist Performance Monitor](https://www.intra2net.com/de/support/antispam/index.php_sort=accuracy_order=desc.html)<br>
:link: [SmarterTools: Recommended SPAM Settings](https://portal.smartertools.com/kb/a2734/recommended-spam-settings.aspx)

