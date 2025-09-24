## IP Address

:question: How many IP addresses does a mail server have?

A long, long time ago, I started with one IP address. The server used the same IP address as the **mail host** and **MX record**.

* Then came the first migration, and I didn't find it fun at all to change the IP address in the DNS and other places.
* Then came TLS, and the fun began. **SSL** and **TLS** can't use the same IP address, so we booked a second one.

I still hadn't thought about this topic, which in retrospect was stupid.

Our provider **Hetzner** offers so-called **Floating IP Addresses**. These can be switched from one server to another as needed.

:bulb: It finally clicked in my brain.<br>

A server's IP address cannot be changed. So I got a third IP address. I changed the SSL IP address to the new one and adjusted the MX record.

Now it looks like this:<br>
:small_orange_diamond: **1. IP address:** This belongs exclusively to the server. nginx serves webmail via this IP address.<br>
:small_orange_diamond: **2. IP address:** SSL, floating IP address.<br>
:small_orange_diamond: **3. IP address:** TLS, floating IP address.<br>

This makes moving to a new server much easier.
I just need to assign the two floating IP addresses to the new server, and that's it.

This way, downtime can be reduced to just a few minutes because the server can be deployed 98% in advance.
We'll discuss this in more detail on the page :link: [Migration from Windows](migration-from-windows).


## Next
:loudspeaker: Let's get started: We install the server:<br><br>
:link: [Preparing the server](Preparing-the-server)<br>
