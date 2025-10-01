:pushpin: This page is under construction and we are still testing. The information may be incorrect and incomplete.

Some spam checks can be performed by **Rspamd** and **SmarterMail**. We now need to decide who will handle which tasks.<br>
The checks affected are:
* Greylisting
* DKIM
* DMARC
* Reverse DNS
* SPF
* Null Sender
* RBLs and URIBLs

I actually wanted SmarterMail to continue checking *DKIM*, *DMARC*, and *SPF*. The reasons for this were:
- When Rspamd fails, at least some spam checks remain.
- It's easier to handle in SmarterMail.

We suffer with two annoying problems with Rspamd:
- Sometimes, emails don't reach Rspamd (1 in 1,000).
- Occasionally, Rspamd doesn't fully scan emails. After four or five checks, Rspamd stops scanning.

In these cases, SmarterMail's checks are the last hope.

### Bad news
A test showed that *DKIM*, *DMARC* and *SPF* are required by other checks. An "rspamadm configdump -m" then displays these errors:

```
cannot register delayed dependency ARC_CHECK -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency ARC_CHECK -> SPF_CHECK: destination SPF_CHECK is missing
cannot register delayed dependency ARC_SIGNED -> DMARC_CHECK: destination DMARC_CHECK is missing
cannot register delayed dependency BIMI_CHECK -> DMARC_CHECK: destination DMARC_CHECK is missing
cannot register delayed dependency KNOWN_MID_CALLBACK -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency PHISHING -> DMARC_CHECK: destination DMARC_CHECK is missing
cannot register delayed dependency RSPAMD_URIBL -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency DWL_DNSWL -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency DBL -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency DMARC_CHECK -> R_SPF_ALLOW: destination R_SPF_ALLOW is missing
cannot register delayed dependency SEM_URIBL_UNKNOWN -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency URIBL_MULTI -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency SURBL_MULTI -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency SEM_URIBL_FRESH15_UNKNOWN -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency WHITELIST_DMARC -> R_DKIM_ALLOW: destination R_DKIM_ALLOW is missing
cannot register delayed dependency WHITELIST_DMARC -> DMARC_CALLBACK: destination DMARC_CALLBACK is missing
cannot register delayed dependency WHITELIST_DMARC -> R_SPF_ALLOW: destination R_SPF_ALLOW is missing
cannot register delayed dependency WHITELIST_SPF -> R_SPF_ALLOW: destination R_SPF_ALLOW is missing
cannot register delayed dependency WHITELIST_SPF_DKIM -> R_DKIM_ALLOW: destination R_DKIM_ALLOW is missing
cannot register delayed dependency WHITELIST_SPF_DKIM -> R_SPF_ALLOW: destination R_SPF_ALLOW is missing
cannot register delayed dependency WHITELIST_DKIM -> R_DKIM_ALLOW: destination R_DKIM_ALLOW is missing
```
### What do we do now?
Let's continue to let Rspamd perform the checks.

To do this, we disable the checks in SmarterMail and check the scoring of the checks in Rspamd.

## Disabling checks in Rspamd

SmarterMail is probably in charge for dealing with *Greylisting*, *DMARC* and *DKIM*.
These services can be disabled in Rspamd by creating these new files:

* `/etc/rspamd/local.d/dkim.conf`
* `/etc/rspamd/local.d/dkim_signing.conf`
* `/etc/rspamd/local.d/dmarc.conf`
* `/etc/rspamd/local.d/greylist.conf`
* `/etc/rspamd/local.d/spf.conf`

Add this line to each file:

```
enabled = false;
```

:point_right: After making these changes, the Rsmapd service must be restarted.

Now let's check whether the modules are actually disabled. To do this, we dump the configuration to the screen:

```
rspamadm configdump -m
```

:point_right: You will see a list of enabled and disabled modules.

The information under **Modules disabled (explicitly)** shows us the explicitly disabled modules.<br>
It should look like this:

```
dkim_signing, greylist, external_relay, spamtrap, rspamd_update, dcc, p0f, elastic, aws_s3, http_headers, gpt, known_senders, contextal
```


## Disabling checks in SmarterMail

## Enabling checks in SmarterMail

Now we check in SmarterMail whether the spam checks are enabled and the weight is assigned correctly.<br>
In WebMail we find the settings under _Settings_, then _Antispam_ and then _Spam Checks_:

| Name        | Settings | Weight |
|-------------|----------|--------|
| DKIM        | Pass Weight<br>Fail Weight<br>None Weight<br>Max message size to verify | 0<br>20<br>10<br>0<br>100 |
| Null Sender |          | 10     |
| Reverse DNS | Reverse DNS File Weight<br>Forward Confirm Fail Weight<br>Forward Confirm Mismatch Weight | 10<br>10<br>5 |
| SPF         | Pass Weight<br>Fail Weight<br>Soft Fail Weight<br>Neutral Weight<br>Permanent Error Weight<br>None Weight | 0<br>10<br>10<br>5<br>10<br>10 |

For all services, at least **Enable Spool Filtering** must be active.<br>
:point_right: These are the default settings that are set during installation.

## Next
:loudspeaker: We'll be there soon, but the blacklists definitely need to be adjusted and expanded: <br><br>
:link: [RBLs and URIBLs](RBLs-and-URIBLs)<br>

### Links
:link: [SmarterTools Knowledge Base: Recommended SPAM Settings](https://portal.smartertools.com/kb/a2734/recommended-spam-settings.aspx)<br>