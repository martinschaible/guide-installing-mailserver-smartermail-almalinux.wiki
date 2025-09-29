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
# This is the nftables configuration for the logrotate utility

/var/log/nftables/nftables.log
{
    # Run daily
    daily
    # Keep 1 month(s) of logs
    rotate 1  
    # If any of the files listed above is missing, skip them silently without
    # emitting any errors
    missingok
    # Ensures that log files are not rotated if they are empty
    notifempty
    # Compress logs, as they are text and compression will save a lot of disk space
    compress
    # Don't compress the log immediately to avoid errors about "file size changed while zipping"
    delaycompress

    # Force rsyslog to reopen the files it's using to write logs
    postrotate
        /usr/lib/rsyslog/rsyslog-rotate
    endscript
}
```

🧯 Unfortunately, this log rotation isn't working as intended yet. The problem will be investigated and resolved soon.

## Next
:loudspeaker: Now we continue with this: We install and configure **nginx**:<br><br>
:link: [Installation nginx](Installation-nginx)<br>
