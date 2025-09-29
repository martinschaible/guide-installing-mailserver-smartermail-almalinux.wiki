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
**nftables** provides a small basic configuration in the file `/etc/nftables/main.nft`. This could be modified and extended, but I don't. I prefer to leave the original files unchanged.

Since I use **nftables** on all servers, I standardized the rules and stored them in different files.

First, we modify the file `/etc/sysconfig/nftables.conf`. We prevent the file `/etc/nftables/main.nft` from being called and insert the line include `"/etc/nftables/core.nft"` instead. The firewall reads this file when it starts.

```
#include "/etc/nftables/main.nft"

include "/etc/nftables/core.nft"
```

The file `/etc/nftables/core.nft` is the basis of the configuration. Every server receives this file.

* Inbound access is limited to the port for SSH access and monitoring.
* All outbound ports are allowed. This could be further restricted.

```
#!/usr/sbin/nft -f

# ------------------------------------------------------------------------------
# This is the core ruleset for all servers. 
# Specific rules for a server are available in the file '/etc/nftables/local.nft'
#
# ------------------------------------------------------------------------------
# I used this template:
# - https://gbe0.com/pages/linux/nftables-configuration-templates/
#
# Wiki:
# - https://wiki.nftables.org
# - https://manpages.debian.org/bullseye/nftables/nft.8.en.html
# 
#
# - List of available portnames (aliases): /etc/services
#
# - Load this by calling: 'nft -f /etc/nftables/core.nft'.
# - View the loaded ruleset: 'nft list ruleset'
#
#
# - CrowdSec or IPBan will add it's rules automatically after starting
# ------------------------------------------------------------------------------
# 1.3 |
# ----|

# ALL rules will be deleted first!
# ------------------------------------------------------------------------------
flush ruleset

# Define Servers
# ------------------------------------------------------------------------------
# n/a 

# Define External IP Addresses
# ------------------------------------------------------------------------------
define IP_EXTERNAL_NETFUSION = xxx.xxx.xxx.xxx

# ------------------------------------------------------------------------------
table inet filter {

    # IPv4 IP's listed in this set will have all inbound IPv4 traffic dropped for 24 hours
    # To add IP's to the set:
    #   nft add element inet filter input_timeout_ipv4 '{ 192.0.2.1, 192.0.2.250 }'
    set input_timeout_ipv4 {
        type ipv4_addr
        flags timeout, interval
        timeout 1d
    }

    # IPv6 IP's listed in this set will have all inbound IPv6 traffic dropped for 24 hours
    # To add IP's to the set:
    #   nft add element inet filter input_timeout_ipv6 '{ 2001:0db8::4 }'
    set input_timeout_ipv6 {
        type ipv6_addr
        flags timeout, interval
        timeout 1d
    }

    # Create the counters for below rules
    counter input_timeout_ipv4 {}
    counter input_timeout_ipv6 {}
    counter input_tcp_no_syn {}
    counter input_tcp_scan_1 {}
    counter input_tcp_scan_2 {}
    counter input_tcp_scan_3 {}
    counter input_tcp_scan_4 {}
    counter input_invalid_state {}
    counter input_icmpv6_required {}
    counter input_icmpv6_ping {}
    counter input_icmpv6_dropped {}
    counter input_icmpv4_required {}
    counter input_icmpv4_ping {}
    counter input_icmpv4_dropped {}
    counter input_traceroute {}
    counter input_policy {}

    chain forward {
        # Drop everything
        type filter hook forward priority 0; policy drop;
    }

    chain input {
        # By default, drop all traffic unless it meets a filter criteria
        # specified by the rules that follow below.
        type filter hook input priority 0; policy drop;

        # Drop traffic early
        # ----------------------------------------------------------------------
        ip saddr @input_timeout_ipv4 counter name input_timeout_ipv4 drop comment "Early drop IPv4 traffic from the prefixes listed in input_timeout_ipv4"
        ip6 saddr @input_timeout_ipv6 counter name input_timeout_ipv6 drop comment "Early drop IPv6 traffic from the prefixes listed in input_timeout_ipv6"

        # Allow all established connections
        # ----------------------------------------------------------------------
        ct state established,related accept comment "Allow established/related connections"

        # Allow all loopback
        # ----------------------------------------------------------------------
        iif lo accept comment "Allow all traffic via loopback interface"

        # Drop TCP traffic with invalid flags
        # ----------------------------------------------------------------------
        tcp flags != syn ct state new log prefix "New TCP without SYN: " counter name input_tcp_no_syn drop comment "Drop new connections that do not have the SYN TCP flag set"
        tcp flags & (fin|syn) == (fin|syn) log prefix "Port scan 1: " counter name input_tcp_scan_1 drop comment "Drop common port scan traffic"
        tcp flags & (syn|rst) == (syn|rst) log prefix "Port scan 2: " counter name input_tcp_scan_2 drop comment "Drop common port scan traffic"
        tcp flags & (fin|syn|rst|psh|ack|urg) < (fin) log prefix "Port scan 3:" counter name input_tcp_scan_3 drop comment "Drop common port scan traffic"
        tcp flags & (fin|syn|rst|psh|ack|urg) == (fin|psh|urg) log prefix "Port scan 4:" counter name input_tcp_scan_4 drop comment "Drop common port scan traffic"

        # Drop invalid connection state traffic
        # ----------------------------------------------------------------------
        ct state invalid log flags all prefix "Invalid conntrack state: " counter name input_invalid_state drop comment "Drop traffic with invalid connection state"

        # Allow SSH
        # ----------------------------------------------------------------------
        tcp dport ssh ct state new accept comment "Allow inbound TCP traffic for SSH"

        # Allow Cockpit
        # ----------------------------------------------------------------------
        tcp dport 9090 ct state new accept comment "Allow inbound TCP traffic for Cockpit"

        # Include monitoring
        # ----------------------------------------------------------------------
        include "/etc/nftables/monitoring.nft"

        #
        #

        # Include server specific ports
        # ----------------------------------------------------------------------
        include "/etc/nftables/local.nft"

        #
        #

        # Allow and rate limit required ICMPv6 types
        # ----------------------------------------------------------------------
        ip6 nexthdr icmpv6 icmpv6 type { destination-unreachable, ind-neighbor-advert, ind-neighbor-solicit,
            mld-listener-query, mld-listener-reduction, mld-listener-report,
            mld2-listener-report, nd-neighbor-advert, nd-neighbor-solicit,
            nd-router-advert, nd-router-solicit, packet-too-big,
            parameter-problem, time-exceeded } counter name input_icmpv6_required accept comment "Allow required ICMPv6 types without rate limit"
        ip6 nexthdr icmpv6 icmpv6 type { echo-reply, echo-request } limit rate 250/second counter name input_icmpv6_ping accept comment "Rate limit IPv4 echo (ping)"
        ip6 nexthdr icmpv6 log flags all prefix "Prohibited ICMPv6: " counter name input_icmpv6_dropped drop comment "Log and drop all other ICMPv6 types"

        # Permit and rate limit required ICMPv4 types
        # ----------------------------------------------------------------------
        ip protocol icmp icmp type { destination-unreachable, source-quench, time-exceeded, parameter-problem } counter name input_icmpv6_required accept comment "Permit required ICMPv4 types without rate limit"
        ip protocol icmp icmp type { echo-reply, echo-request } limit rate 250/second counter  name input_icmpv4_ping accept comment "Rate limit IPv4 echo (ping)"
        ip protocol icmp log flags all prefix "Prohibited ICMPv4: " counter name input_icmpv4_dropped drop comment "Log and drop all other ICMPv4 types"

        # Permit and rate limit traceroute
        # ----------------------------------------------------------------------
        udp dport 33434-33524 limit rate 50/second counter name input_traceroute accept comment "Rate limit traceroute"

        # Drop unmatched traffic
        # ---------------------------------------------------------------------- 
        counter name input_policy log prefix "Default policy: "
    }

    chain output {
        # Permit everything
        # ----------------------------------------------------------------------
        type filter hook output priority 0; policy accept

        # Permit selected ports 
        # ----------------------------------------------------------------------
        # type filter hook output priority 0; policy drop;
        # ct state related,established accept
        # oif lo accept
        # udp dport { 53, 123 } accept
        # tcp dport { 53, 80, 443 } accept
        # icmp type echo-request accept
    }
}

```

:small_blue_diamond: **Monitoring** like SNMP, Zabbix, PRTG gets its own rules, which are loaded from the file `/etc/nftables/monitoring.nft`.<br>
:small_blue_diamond: Each server receives the specific file `/etc/nftables/local.nft`, which contains rules for its desired use.<br>
:small_blue_diamond: For **SmarterMail**, the mail server-specific ports must be allowed.<br>
:small_blue_diamond: Rspamd doesn't require any separate settings.<br>

This is the file:
```
# ------------------------------------------------------------------------------
# This is the additional ruleset for a specific server.
#
# ----------------------|
# Server: <HostName>    |
# ------------------------------------------------------------------------------
# 1.3 |
# ----|

# Allow http and https requests
# ------------------------------------------------------------------------------
tcp dport {http, https} ct state new accept comment "Allow inbound TCP traffic for websites"

# Allow Access to Mail Services
# ------------------------------------------------------------------------------
tcp dport {smtp, 465, 587} accept comment "Allow inbound TCP traffic for EMail - SMTP"
tcp dport {imap, imaps} accept comment "Allow inbound TCP traffic for EMail - IMAP"
tcp dport {pop3, pop3s} accept comment "Allow inbound TCP traffic for EMail - POP3"
```

:point_right: Don’t worry: You can download the files from here.

Now let’s load the new ruleset:
```
nft -f /etc/nftables/core.nft
```

We can see the result right away:
```
nft list ruleset
```

Better: The rule set can be conveniently read in a text file:
```
nft list ruleset >/tmp/ruleset.txt
```

The firewall is now fully configured.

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
