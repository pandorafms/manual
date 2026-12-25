# Alerts

Alert templates, actions and commands, and their assignment to modules.

## Options

<div class="cli-index" markdown>

- [`--create_template_module`](#create_template_module)
- [`--delete_template_module`](#delete_template_module)
- [`--create_template_action`](#create_template_action)
- [`--delete_template_action`](#delete_template_action)
- [`--disable_alerts`](#disable_alerts)
- [`--enable_alerts`](#enable_alerts)
- [`--create_alert_template`](#create_alert_template)
- [`--delete_alert_template`](#delete_alert_template)
- [`--create_alert_command`](#create_alert_command)
- [`--get_alert_commands`](#get_alert_commands)
- [`--get_alert_actions`](#get_alert_actions)
- [`--get_alert_actions_meta`](#get_alert_actions_meta)
- [`--update_alert_template`](#update_alert_template)
- [`--validate_all_alerts`](#validate_all_alerts)
- [`--validate_alert`](#validate_alert)
- [`--create_special_day`](#create_special_day)
- [`--delete_special_day`](#delete_special_day)
- [`--update_special_day`](#update_special_day)
- [`--create_data_module_from_local_component`](#create_data_module_from_local_component)
- [`--create_local_component`](#create_local_component)

</div>

**`--create_template_module`** `<template_name> <module_name> <agent_name>` `[<use_alias>]`{ .cli-optional }  
Add alert template to module
{: #create_template_module .cli-option }

**`--delete_template_module`** `<template_name> <module_name> <agent_name>` `[<use_alias>]`{ .cli-optional }  
Delete alert template from module
{: #delete_template_module .cli-option }

**`--create_template_action`** `<action_name> <template_name> <module_name> <agent_name>` `[<fires_min> <fires_max> <use_alias>]`{ .cli-optional }  
Add alert action to module-template
{: #create_template_action .cli-option }

**`--delete_template_action`** `<action_name> <template_name> <module_name> <agent_name>` `[<use_alias>]`{ .cli-optional }  
Delete alert action from module-template
{: #delete_template_action .cli-option }

**`--disable_alerts`**  
Disable alerts in all groups (system wide)
{: #disable_alerts .cli-option }

**`--enable_alerts`**  
Enable alerts in all groups (system wide)
{: #enable_alerts .cli-option }

**`--create_alert_template`** `<template_name> <condition_type_serialized> <time_from> <time_to>` `[<description> <group_name> <field1> <field2> <field3> <priority> <default_action> <days> <time_threshold> <min_alerts> <max_alerts> <alert_recovery> <field2_recovery> <field3_recovery> <condition_type_separator>]`{ .cli-optional }  
Create alert template
{: #create_alert_template .cli-option }

**`--delete_alert_template`** `<template_name>`  
Delete alert template
{: #delete_alert_template .cli-option }

**`--create_alert_command`** `<command_name> <comand> [<id_group> <description> <internal> <fields_descriptions> <fields_values>`  
Create alert command
{: #create_alert_command .cli-option }

**`--get_alert_commands`** `[<command_name> <comand> <id_group> <description> <internal>]`{ .cli-optional }  
Displays all alert commands
{: #get_alert_commands .cli-option }

**`--get_alert_actions`** `[<action_name> <separator> <return_type>]`{ .cli-optional }  
get all alert actions
{: #get_alert_actions .cli-option }

**`--get_alert_actions_meta`** `[<server_name> <action_name> <separator> <return_type>]`{ .cli-optional }  
get all alert actions in nodes
{: #get_alert_actions_meta .cli-option }

**`--update_alert_template`** `<template_name> <field_to_change> <new_value>`  
Update a field of an alert template
{: #update_alert_template .cli-option }

**`--validate_all_alerts`**  
Validate all the alerts
{: #validate_all_alerts .cli-option }

**`--validate_alert`** `<template_name> <agent_id> <module_id>` `[<use_alias>]`{ .cli-optional }  
Validate alert given angent, module and alert
{: #validate_alert .cli-option }

**`--create_special_day`** `<special_day> <calendar_name> <same_day> <description> <group>`  
Create special day
{: #create_special_day .cli-option }

**`--delete_special_day`** `<special_day>`  
Delete special day
{: #delete_special_day .cli-option }

**`--update_special_day`** `<special_day> <field_to_change> <new_value>`  
Update a field of a special day
{: #update_special_day .cli-option }

**`--create_data_module_from_local_component`** `<agent_name> <component_name>` `[<use_alias>]`{ .cli-optional }  
Create a new data module from a local component
{: #create_data_module_from_local_component .cli-option }

**`--create_local_component`** `<component_name> <data>` `[<description> <id_os> <os_version> <id_network_component_group> <type> <min> <max> <module_interval> <id_module_group> <history_data> <min_warning> <max_warning> <str_warning> <min_critical> <max_critical> <str_critical> <min_ff_event> <post_process> <unit> <wizard_level> <critical_instructions> <warning_instructions> <unknown_instructions> <critical_inverse> <warning_inverse> <id_category> <disabled_types_event> <tags> <min_ff_event_normal> <min_ff_event_warning> <min_ff_event_critical> <each_ff> <ff_timeout>]`{ .cli-optional }  
Create local component
{: #create_local_component .cli-option }

## Examples

```bash
# attach an alert template to a module
pandora_manage /etc/pandora/pandora_server.conf --create_template_module 'Critical condition' cpu_load web1

# add an action to that template
pandora_manage /etc/pandora/pandora_server.conf --create_template_action 'Send email' 'Critical condition' cpu_load web1
```

*Generated automatically from `help_screen()` in `pandorafms/pandora_server/util/pandora_manage.pl` (version `8.0NG.805 Build 260915`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make admin-cli-ref`.*
{: .ref-source }
