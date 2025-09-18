**nftables** is already preinstalled on AlmaLinux 10. We only need to configure it.

The service should start automatically when the system starts:

```
systemctl enable nftables
```

Now we start the service and check it right away:

```
systemctl start nftables
systemctl status nftables
```

### Konfiguration
The firewall requires a **rule set**. Since I use **nftables** on all servers, I standardized the rules and stored them in different files. I left the original rules untouched:

*
*



:point_right: Of course, you can use **firewalld** or any other firewall.