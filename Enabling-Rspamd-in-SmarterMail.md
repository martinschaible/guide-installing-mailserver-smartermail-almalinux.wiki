This part is very easy. Login to your SmarterMail Server as an administrator, choose "Antispam" and click on "New Server" at *Remote Rspam Servers*.

### Rspamd is installed locally:
✏️ Enter *name* for this server. Use, eg. **Local Rspamd**.<br>
✏️ Enter *Rspamd Server Address*. Use **http:\//127.0.0.1:11334**<br>

### Rspamd is installed on a remote server:
✏️ Enter *name* for this server. I use the DNS name of my Rspamd Server, eg. **rspamd.mydomain.ch**.<br>
✏️ Enter *Rspamd Server Address*. Add the full address of the server like: **https:\//rspamd.mydomain.ch**<br>

✏️ Enter *Checkv2 Endpoint*, which is **/checkv2**<br>
✏️ Enter *Learnspam Endpoint*, which is **/learnspam**<br>
✏️ Enter *Learnham Endpoint*, which is **/learnham**<br>

Save this configuration.

On the same page hit "Spam Checks" and click " Remote Rspamd"<br>
:heavy_check_mark: Activate *Enable Spool Filtering*.<br>
✏️ Set the Scoring Factor to *1.7*<br>
✏️ Set the Client Timeout to *90* seconds.<br>

Save this configuration.

:point_right: Rspamd marks an email as spam starting at 6 points. SmarterMail, however, only marks it as spam starting at 10 points. The scoring factor perfectly balances this.<br>
:point_right: For initial testing, it makes sense to set the scoring factor to 0️⃣. This prevents emails from being marked as spam.

Then head over the UI of Rspamd.

:point_right: Login and click on *History*. You should see the first processed mails!

You should be very happy now 😄 At least, i was.

## Next
:loudspeaker: **SmarterMail** and **Rspamd** may overlap in their spam checking methods. We now need to decide which software is responsible for which tests:<br><br>
:link: [Settings SmarterMail versus Rspamd](Settings-SmarterMail-versus-Rspamd)<br>
