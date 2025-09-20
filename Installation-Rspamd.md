## Installing dependencies

:point_right: Remember that the [EPEL repository](Preparing-the-server#epel-repository) must be installed beforehand.

### Redis
Rspamd uses **Redis** as a storage for non-volatile data. Let's install Redis now:

```  
dnf install redis
```

Redis must start automatically after a system start:

```
systemctl enable redis
```

The general setting `supervised` needs to be changed from `no` to `systemd`. The can be changed in the file `/etc/redis.conf`.

```
supervised systemd
```

Let's now start Redis and check the status:

```
systemctl start redis
systemctl status redis
```

Finally ping should answer us with a nice PONG:

```
redis-cli ping
```
## Next
:boom: The very last step: **Rspamd **must be enabled in **SmarterMail**:<br>
:link: [Enabling Rspamd in SmarterMail](Enabling-Rspamd-in-SmarterMail)<br>

## Links
:link: [Redis](https://redis.io)<br>
