Before we install any more software, we need to take care of the **certificates**.

The goal is to store all necessary certificates in a **central location** on the server. Software can then reference them directly or via a symbolic link.

I use the folder ´/etc/ssl/certs´ as the base folder.