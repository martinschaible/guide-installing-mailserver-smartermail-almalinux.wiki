It's sometimes astonishing how the topic of monitoring is neglected or ignored.

:boom: **A mail server must be monitored**. Period.

I added this to the monitoring:<br>
:small_blue_diamond: nginx Service<br>
:small_blue_diamond: Rspamd Service<br>
:small_blue_diamond: redis Service<br>
:small_blue_diamond: Active HTTPS check: Availability of the WebGUI by checking a keyword.<br>
:small_blue_diamond: Expiration date of the certificate.<br>
:small_blue_diamond: number of files in the spool folder of SmarterMail.<br>