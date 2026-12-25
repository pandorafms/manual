# Events

Events, event comments, filtering and validation.

## Options

<div class="cli-index" markdown>

- [`--create_event`](#create_event)
- [`--update_event_custom_id`](#update_event_custom_id)
- [`--validate_event`](#validate_event)
- [`--validate_event_id`](#validate_event_id)
- [`--get_event_info`](#get_event_info)
- [`--get_event_lifetime`](#get_event_lifetime)
- [`--add_event_comment`](#add_event_comment)
- [`--event_in_progress`](#event_in_progress)

</div>

**`--create_event`** `<event> <event_type> <group_name>` `[<agent_name> <module_name> <event_status> <severity> <template_name> <user_name> <comment> <source> <id_extra> <tags> <custom_data_json> <force_create_agent> <critical_instructions> <warning_instructions> <unknown_instructions> <use_alias> <server_id> <event_custom_id> <default_instructions>]`{ .cli-optional }  
Add event
{: #create_event .cli-option }

**`--update_event_custom_id`** `<event> <event_custom_id>`  
Update Event Custom ID
{: #update_event_custom_id .cli-option }

**`--validate_event`** `<agent_name> <module_name> <datetime_min> <datetime_max> <user_name> <criticity> <template_name>` `[<use_alias>]`{ .cli-optional }  
Validate events
{: #validate_event .cli-option }

**`--validate_event_id`** `<event_id>`  
Validate event given a event id
{: #validate_event_id .cli-option }

**`--get_event_info`** `<event_id>` `[<csv_separator>]`{ .cli-optional }  
Show info about a event given a event id
{: #get_event_info .cli-option }

**`--get_event_lifetime`** `<event_id>` `[<sla_response_minutes> <sla_resolution_minutes> [<server_id>]]`{ .cli-optional }  
Show lifetime history and SLA data for an event
{: #get_event_lifetime .cli-option }

**`--add_event_comment`** `<event_id> <user_name> <comment>`  
Add event's comment
{: #add_event_comment .cli-option }

**`--event_in_progress`** `<id_event>`  
Set event in progress
{: #event_in_progress .cli-option }

## Examples

```bash
# raise a system event
pandora_manage /etc/pandora/pandora_server.conf --create_event 'Scheduled restart' system 'Servers'

# validate one event by id
pandora_manage /etc/pandora/pandora_server.conf --validate_event_id 1234
```

*Generated automatically from `help_screen()` in `pandorafms/pandora_server/util/pandora_manage.pl` (version `8.0NG.805 Build 260915`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make admin-cli-ref`.*
{: .ref-source }
