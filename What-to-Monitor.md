It's sometimes astonishing how the topic of monitoring is neglected or ignored.

:boom: **A mail server must be monitored**. Period.

Old text:
What happens, if Rspamd fails? Probably the spool folder from SmarterMail will overflow.

Our monitoring software checks already the number of files in the spool folder of SmarterMail.

Additionally i added this to the monitoring:

* nginx Service
* Rspamd Service
* redis Service
* Active HTTPS check: Availability of the WebGUi by checking a keyword.
* Expiration date of the certificate.

<br>
:link: [Wiki Home](home)