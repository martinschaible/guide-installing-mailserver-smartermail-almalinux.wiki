**nftables** is already preinstalled on AlmaLinux 10. We only need to configure it.

:point_right: Of course, you can use **firewalld** or any other firewall.<br>

The service should start automatically when the system starts:

```
systemctl enable nftables
```

Now we start the service and check it right away:

```
systemctl start nftables
systemctl status nftables
```

## Configuration
The firewall requires a **rule set**. Since I use **nftables** on all servers, I standardized the rules and stored them in different files. I left the original rules untouched:

*
*


We can see the result right away:
```
nft list ruleset
```

Better: The rule set can be conveniently read in a text file:
```
nft list ruleset >/tmp/ruleset.txt
```

### Apply rule set at startup

### Log Rotate
Finally, we create the file `/etc/lograte.d/nftables` with the following content:

```
var/log/nftables/*log
{
    daily
    rotate 10
    daily
    missingok
    notifempty
    compress
    postrotate
        invoke-rc.d rsyslog rotate > /dev/null
    endscript
}
```

🧯 Unfortunately, this isn't working as intended yet, but CSI nftables will soon examine the crime scene.

## Next
:loudspeaker: Now we continue with this: We install and configure **nginx**:<br><br>
:link: [Installation nginx](Installation-nginx)<br>
