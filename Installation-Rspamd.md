## Installing dependencies

:point_right: Remember that the [EPEL repository](Preparing-the-server#epel-repository) must be installed beforehand.

### Valkey
Rspamd uses **Redis** as a storage for non-volatile data.

:boom: Because of License change (non OpenSource), **redis **was replaced by **valkey **(an OpenSource fork) in **AlmaLinux 10**.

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
systemctl valkey valkey
systemctl valkey valkey
```

Finally ping should answer us with a nice PONG:

```
redis-cli ping
```

Let’s see the version of Redis:
```
redis-server --version
```

## Next
:boom: The very last step: **Rspamd **must be enabled in **SmarterMail**:<br>
:link: [Enabling Rspamd in SmarterMail](Enabling-Rspamd-in-SmarterMail)<br>

## Links
:link: [Valkey](https://valkey.io)<br>
