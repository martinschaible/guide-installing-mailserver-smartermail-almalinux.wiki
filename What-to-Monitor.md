It's sometimes astonishing how the topic of monitoring is neglected or ignored.
But I'm sure you're using monitoring software like **Zabbix** or **PRTG**, right?

:boom: **A mail server must be monitored**. Period.

I use **Zabbix**. When adding a new server, you should assign it the **ICMP Ping** and **Linux by Zabbix agent** templates.
This already monitors many values ​​from the operating system.

In addition, there are specific values ​​such as:<br>
:small_blue_diamond: nginx Service<br>
:small_blue_diamond: Rspamd Service<br>
:small_blue_diamond: valkey Service<br>
:small_blue_diamond: Active HTTPS check: Availability of the WebGUI by checking a keyword.<br>
:small_blue_diamond: Expiration date of the certificate.<br>
:small_blue_diamond: number of files in the spool folder of SmarterMail.<br>

:point_right: If I have more time and someone is interested, I could document it. Let me know.<br>
