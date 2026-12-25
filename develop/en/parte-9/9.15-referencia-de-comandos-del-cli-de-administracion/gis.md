# GIS

GIS data and maps.

## Options

**`--get_gis_agent`** `<agent_id>`  
Gets agent GIS information
{: #get_gis_agent .cli-option }

**`--insert_gis_data`** `<agent_id>` `[<latitude>] [<longitude>] [<altitude>]`{ .cli-optional }  
Sets new GIS data for specified agent
{: #insert_gis_data .cli-option }

## Examples

```bash
# read the position of an agent
pandora_manage /etc/pandora/pandora_server.conf --get_gis_agent 42

# set it from latitude and longitude
pandora_manage /etc/pandora/pandora_server.conf --insert_gis_data 42 40.4168 -3.7038
```

*Generated automatically from `help_screen()` in `pandorafms/pandora_server/util/pandora_manage.pl` (version `8.0NG.805 Build 260915`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make admin-cli-ref`.*
{: .ref-source }
