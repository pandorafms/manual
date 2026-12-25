# SIEM

SIEM rules, sources and alerts.

## Options

**`--parse_siem_log`** `<log_line> <source_id>` `[<source_type>]`{ .cli-optional }  
Parses log line and returns matching SIEM decoders and rules
{: #parse_siem_log .cli-option }

## Examples

```bash
# parse one log line as source 3
pandora_manage /etc/pandora/pandora_server.conf --parse_siem_log 'Jan  1 00:00:00 host sshd[1]: Failed password for root' 3
```

*Generated automatically from `help_screen()` in `pandorafms/pandora_server/util/pandora_manage.pl` (version `8.0NG.805 Build 260915`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make admin-cli-ref`.*
{: .ref-source }
