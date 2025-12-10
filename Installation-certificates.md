Before we install any more software, we need to take care of the **certificates**.

The goal is to store all necessary certificates in a **central location** on the server. Software can then reference them directly or via a symbolic link.

I use the folder `/etc/ssl/certs` as the base folder.

Then I create a folder using certificates. For example:<br>
:small_blue_diamond: *star.mydomain.ch* for a wildcard certificate or<br>
:small_blue_diamond: simply *mydomain.ch* for a regular certificate.<br>

:point_right: A wildcard certificate is best suited for a mail server.

We need this certificate for:

- Default Website
- SmarterMail
- WebMail proxy
- Rspamd proxy