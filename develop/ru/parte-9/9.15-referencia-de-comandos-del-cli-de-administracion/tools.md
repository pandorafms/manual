# Tools

Maintenance commands for the server processes and for the console.

## Options

**`--exec_from_file`** `<file_path> <option_to_execute> <option_params>`  
Execute any CLI option with macros from CSV file
{: #exec_from_file .cli-option }

**`--create_snmp_trap`** `<name> <oid> <description> <severity>`  
Create a new trap definition. Severity 0 (Maintenance), 1(Info) , 2 (Normal), 3 (Warning), 4 (Critical), 5 (Minor) and 6 (Major)
{: #create_snmp_trap .cli-option }

**`--start_snmptrapd`** `[no parameters needed]`{ .cli-optional }  
Start the snmptrap process or restart if it is running
{: #start_snmptrapd .cli-option }

## Examples

```bash
# start the SNMP trap daemon
pandora_manage /etc/pandora/pandora_server.conf --start_snmptrapd
```

*Generated automatically from `help_screen()` in `pandorafms/pandora_server/util/pandora_manage.pl` (version `8.0NG.805 Build 260915`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make admin-cli-ref`.*
{: .ref-source }
