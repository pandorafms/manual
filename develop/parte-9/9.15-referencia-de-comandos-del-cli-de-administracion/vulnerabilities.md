# Vulnerabilities

Vulnerability checks and the local vulnerability database.

## Options

**`--check_vulnerabilities`** `<software> <version>` `[<os_version>]`{ .cli-optional }  
Parses software version and returns matching vulnerabilities found
{: #check_vulnerabilities .cli-option }

## Examples

```bash
# check one software version against the local database
pandora_manage /etc/pandora/pandora_server.conf --check_vulnerabilities openssl 1.1.1k
```

*Generated automatically from `help_screen()` in `pandorafms/pandora_server/util/pandora_manage.pl` (version `8.0NG.805 Build 260915`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make admin-cli-ref`.*
{: .ref-source }
