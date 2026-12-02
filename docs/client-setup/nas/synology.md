---
icon: simple/synology
---

# Configure Dynamic DNS on Synology

Use the built-in DDNS client in Synology DSM 7 to send updates to DNSbun. Have
your DNSbun installation key ID and saved installation password ready.

## Add DNSbun as a custom provider

In DSM, open **Control Panel → External Access → DDNS → Customize Service
Provider**. Enter `DNSbun` as the **Service Provider** and paste this **Query
URL** as a single line.

``` text
https://__USERNAME__:__PASSWORD__@update.dnsbun.com/nic/update?hostname=__HOSTNAME__&myip=__MYIP__
```

Save the provider with the placeholders as shown. DSM fills them in from the
DDNS entry and the external IP address it detects.

## Add the DDNS entry

On the **DDNS** tab, select **Add** and enter these settings.

| Field | Value |
| --- | --- |
| Service provider | `DNSbun` |
| Hostname | `all.dnsbun.com` for all configured destinations, or a specific configured hostname such as `home.example.com` |
| Username/Email | Your DNSbun installation key ID |
| Password/Key | Your saved DNSbun installation password |

## Verify the update

Click **Test Connection**, then save the entry if the test succeeds. Check the
incoming update and its destination results in the DNSbun console. If DSM
reports an authentication error, check the installation credentials and make
sure both credential placeholders are present in the Query URL.

## References

- [Synology DSM 7 DDNS settings](https://kb.synology.com/index.php/en-us/DSM/help/DSM/AdminCenter/connection_ddns?version=7)
