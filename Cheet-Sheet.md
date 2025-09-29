## SmarterMail

### Directories

SmarterMail lives in the following directories:<br>
:file_folder: /etc/smartermail<br>
:file_folder: /var/lib/smartermail<br>

## Rspamd

### Directories

Rspamd lives in the following directories:

:file_folder: /etc/rspamd/local.d<br>
:file_folder: /etc/rspamd/maps.d<br>
:file_folder: /etc/rspamd/modules.d<br>
:file_folder: /etc/rspamd/override.d<br>
:file_folder: /etc/rspamd/scores.d<br>
:file_folder: /usr/share/rspamd<br>
:file_folder: /var/lib/rspamd<br>

:heavy_exclamation_mark: We *only* change files in the folders `/etc/rspamd/local.d` and `/etc/rspamd/override.d`:heavy_exclamation_mark:

Rspamd can display the complete configuration.
The information is so large that we're redirecting it to a file:

```
rspamadm configdump > /etc/rspamd/configdump.txt
```

