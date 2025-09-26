## Installation dependencies

:point_right: Remember that the [EPEL repository](Preparing-the-server#epel-repository) must be installed beforehand. 

### Valkey
Rspamd uses **Redis** as a storage for non-volatile data.

:boom: Because of License change (non OpenSource), **redis** was replaced by **valkey** (an OpenSource fork) in **AlmaLinux 10**.

To install valkey, the optional repository **AlmaLinux Release Devel repository** must first be installed:

```
dnf install almalinux-release-devel
```

Now we are ready to install valkey:
```
dnf install valkey
dnf install valkey-compat-redis
```

Valkey must start automatically after a system start:

```
systemctl enable valkey
```

The general setting `supervised` needs to be changed from `no` to `systemd`. The can be changed in the file `/etc/valkey/valkey.conf`.

```
supervised systemd
```

Let's now start Valkey and check the status:

```
systemctl start valkey
systemctl status valkey
```

Finally ping should answer us with a nice PONG:

```
valkey-cli ping
```

Let’s see the version of Valkey:
```
valkey-server --version
```

It should return Version **8.0.x** (September 2025).

## Installation Rspamd
The installation itself is quite simple. We will install the latest stable version of **Rspamd** from its official repository.
First we need to download the product. Depending the OS you use, this page should be read: [Rspamd Downloads](https://www.rspamd.com/downloads.html).

For **AlmaLinux 10** we continue with this:

```
curl https://rspamd.com/rpm-stable/centos-10/rspamd.repo > /etc/yum.repos.d/rspamd.repo
rpm --import https://rspamd.com/rpm-stable/gpg.key
```

This is the content of the file `/etc/yum.repos.d/rspamd.repo`:

```
[rspamd]
name=Rspamd stable repository
baseurl=http://rspamd.com/rpm-stable/centos-10/$basearch
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=http://rspamd.com/rpm/rspamd.asc
```

The installation can be started:

```
dnf install rspamd
```

The product should start at startup of the server:

```
systemctl enable rspamd
```

:point_right: Before we start Rspamd for the first time, we need to provide a suitable configuration.

After starting Rspamd, i had many errors related to Redis in the log. Replacing `localhost` with `127.0.0.1` did help.
Create the new file `/etc/rspamd/local.d/redis.conf` and these two settings:
```
read_servers = "127.0.0.1:6379";
write_servers = "127.0.0.1:6379";
```

## Configuration Rspamd
* Originally the **timeout** is set to 1 second and the numbers of sockets is set to 16.
* We increase the values ​​for **dns_max_requests** from 64 to 128.
* We increase the values ​​for the **task_timeout** from 8 to 60 seconds.

Create this file `/etc/rspamd/local.d/options.inc` and add the content:

```
# Increasing timeout and sockets
# ------------------------------------------------------------------------------
# -> Restart Rspamd and check the settings with:

# "rspamadm configdump -m"
# "rspamadm configdump > /etc/rspamd/configdump.txt"

dns_max_requests = 128;

dns {
    timeout = 30s;
    sockets = 32;
    retransmits = 5;
}

task_timeout = 60s;
```

Rspamd rejects mails after reaching a score of 15. I think, that rejecting mails is a bad idea and can cause legal problems. Therefore i have set the score to a very high value by creating the file `/etc/rspamd/local.d/actions.conf`:

```
reject = 500;
```

We need to change the backend for statistics from **sqlite** to **redis** by creating the file `/etc/rspamd/local.d/classifier-bayes.conf`. Add these settings:

```
servers = "127.0.0.1";
backend = "redis";
```

We need a worker configuration. It defines the address where the worker should accept connections.
This file needs to be created: `/etc/rspamd/local.d/worker-normal.inc`. Add this setting:

```
bind_socket = "127.0.0.1:11333";
```

Rspamd talks with the mailserver over the same URL like the WebGUI. We have add the IP address of the mail server as secure IP address to the file `/etc/rspamd/local.d/worker-controller.inc`:

```
secure_ip = "127.0.0.1, xxx.xxx.xxx.xxx";
```

:point_right: If Rspamd is installed **on the same server** as SmarterMail, this step is not necessary. The Communication occurs directly and without the proxy.

Now the password for accessing the **WebGui** must be set. This will be done on the shell with the commandline administration tool. Enter this:

```
rspamadm pw
```

You will be asked to enter a passphrase. The result is a encrypted password.
Create the file `/etc/rspamd/local.d/worker-controller.inc` and enter the password:

```
password = "$1$jhicbyeuiktgikkks7in6mecr5bycmok$boniuegw5zfc77pfbqf14bjdxmzd3yajnngwdekzwhjk1daqjixb";
```

## First Start!
Before we start Rspamd, we check the configuration for errors. Any typos would now be revealed.
```
rspamadm configtest
```

The result is a simple **syntax okay**. So far, so good.

Finally we can start the service and we check the status:

```
systemctl start rspamd
systemctl status rspamd
```

:arrow_right: Check now the log file `var/log/rspamd/rspamd.log`. Watchout for any errors.<br>
:arrow_right: Rspamd will be busy for a few minutes. The log file will grow quite a bit.

## Check listening ports

```
netstat -tlnp | grep rspamd
```

The result should look like this:

```
tcp        0      0 127.0.0.1:11332         0.0.0.0:*               LISTEN      2476427/rspamd: mai 
tcp        0      0 127.0.0.1:11333         0.0.0.0:*               LISTEN      2476427/rspamd: mai 
tcp        0      0 127.0.0.1:11334         0.0.0.0:*               LISTEN      2476427/rspamd: mai 
tcp6       0      0 ::1:11334               :::*                    LISTEN      2476427/rspamd: mai 
tcp6       0      0 ::1:11332               :::*                    LISTEN      2476427/rspamd: mai 
```


## Communication Check
Now we check whether Rspamd responds to requests:

```
curl 127.0.0.1:11333/checkv2
```

Rspamd dumps some results:

```
{"is_skipped":false,"score":15.0,"required_score":500.0,"action":"add header","thresholds":{"reject":500.0,"add header":6.0,"greylist":4.0},"symbols":{"COMPLETELY_EMPTY":{"name":"COMPLETELY_EMPTY","score":15.0,"metric_score":15.0}},"messages":{},"time_real":0.009913,"milter":{"remove_headers":{"X-Rspamd-Queue-Id":0,"X-Spamd-Result":0,"X-Rspamd-Action":0,"X-Spam":0,"X-Rspamd-Server":0},"add_headers":{"X-Rspamd-Action":{"value":"add header","order":-1},"X-Rspamd-Server":{"value":"rspamd.mydomain.ch","order":-1},"X-Spamd-Result":{"value":"default: False [15.00 / 500.00];\r\n\tCOMPLETELY_EMPTY(15.00)[]","order":-1}}}}
```

Rspamd listens on port **11334**. The proxy then uses this port with nginx.

Let’s quickly check whether WebUI is working:
```
curl 127.0.0.1:11334
```

Tons of HTML stuff now scrolls through. That's a good thing!

So far so good.

We've already created and configured the proxy for Rspamd. The admin area should be accessible.

## Next
:loudspeaker: Now comes the putting everything together: **Rspamd** must be enabled in **SmarterMail**:<br><br>
:link: [Enabling Rspamd in SmarterMail](Enabling-Rspamd-in-SmarterMail)<br>

## Links
:link: [Valkey](https://valkey.io)<br>
:link: [Deploying Rspamd For Use With SmarterMail](https://portal.smartertools.com/kb/a3595/deploying-rspamd-for-use-with-smartermail.aspx?KBSearchID=904007)<br>
:link: [Rspamd Documentation](https://docs.rspamd.com)<br>
:link: [Rspamd Github](https://github.com/rspamd/rspamd)<br>
