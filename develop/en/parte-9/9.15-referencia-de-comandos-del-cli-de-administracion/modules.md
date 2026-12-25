# Modules

Modules of every kind, module groups, components and the data written into a module.

## Options

<div class="cli-index" markdown>

- [`--create_data_module`](#create_data_module)
- [`--create_web_module`](#create_web_module)
- [`--create_network_module`](#create_network_module)
- [`--create_snmp_module`](#create_snmp_module)
- [`--create_plugin_module`](#create_plugin_module)
- [`--get_module_group`](#get_module_group)
- [`--create_module_group`](#create_module_group)
- [`--module_group_synch`](#module_group_synch)
- [`--delete_module`](#delete_module)
- [`--data_module`](#data_module)
- [`--get_module_data`](#get_module_data)
- [`--delete_data`](#delete_data)
- [`--update_module`](#update_module)
- [`--get_agents_module_current_data`](#get_agents_module_current_data)
- [`--create_network_module_from_component`](#create_network_module_from_component)
- [`--create_network_component`](#create_network_component)
- [`--create_synthetic`](#create_synthetic)

</div>

**`--create_data_module`** `<module_name> <module_type> <agent_name>` `[<description> <module_group> <min> <max> <post_process> <interval> <warning_min> <warning_max> <critical_min> <critical_max> <history_data> <definition_file> <warning_str> <critical_str> <unknown_events> <ff_threshold> <each_ff> <ff_threshold_normal> <ff_threshold_warning> <ff_threshold_critical> <ff_timeout> <warning_inverse> <critical_inverse> <critical_instructions> <warning_instructions> <unknown_instructions> <use_alias> <ignore_unknown> <warning_time>]`{ .cli-optional }  
Add data server module to agent
{: #create_data_module .cli-option }

**`--create_web_module`** `<module_name> <module_type> <agent_name> [<description> <module_group> <min> <max> <post_process> <interval> <warning_min> <warning_max> <critical_min> <critical_max> <history_data> <retries> <requests> <agent_browser_id> <auth_server> <auth_realm> <definition_file> <proxy_url> <proxy_auth_login> <proxy_auth_password> <warning_str> <critical_str> <unknown_events> <ff_threshold> <each_ff> <ff_threshold_normal> <ff_threshold_warning> <ff_threshold_critical> <ff_timeout> <warning_inverse> <critical_inverse> <critical_instructions> <warning_instructions> <unknown_instructions> <use_alias> <ignore_unknown> <warning_time>]. The valid data types are web_data, web_proc, web_content_data or web_content_string`  
Add web server module to agent
{: #create_web_module .cli-option }

**`--create_network_module`** `<module_name> <module_type> <agent_name> <module_address>` `[<module_port> <description> <module_group> <min> <max> <post_process> <interval> <warning_min> <warning_max> <critical_min> <critical_max> <history_data> <ff_threshold> <warning_str> <critical_str> <unknown_events> <each_ff> <ff_threshold_normal> <ff_threshold_warning> <ff_threshold_critical> <timeout> <retries> <critical_instructions> <warning_instructions> <unknown_instructions> <warning_inverse> <critical_inverse> <use_alias> <ignore_unknown> <warning_time>]`{ .cli-optional }  
Add not snmp network module to agent
{: #create_network_module .cli-option }

**`--create_snmp_module`** `<module_name> <module_type> <agent_name> <module_address> <module_port> <version> [<community> <oid> <description> <module_group> <min> <max> <post_process> <interval> <warning_min> <warning_max> <critical_min> <critical_max> <history_data> <snmp3_priv_method> <snmp3_priv_pass> <snmp3_sec_level> <snmp3_auth_method> <snmp3_auth_user> <snmp3_auth_pass> <ff_threshold> <warning_str> <critical_str> <unknown_events> <each_ff> <ff_threshold_normal> <ff_threshold_warning> <ff_threshold_critical> <timeout> <retries> <use_alias> <ignore_unknown>] <critical_instructions> <warning_instructions> <unknown_instructions> <warning_inverse> <critical_inverse> <warning_time>]`  
Add snmp network module to agent
{: #create_snmp_module .cli-option }

**`--create_plugin_module`** `<module_name> <module_type> <agent_name> <module_address> <module_port> <plugin_name> <user> <password> <parameters>` `[<description> <module_group> <min> <max> <post_process> <interval> <warning_min> <warning_max> <critical_min> <critical_max> <history_data> <ff_threshold> <warning_str> <critical_str> <unknown_events> <each_ff> <ff_threshold_normal> <ff_threshold_warning> <ff_threshold_critical> <timeout> <critical_instructions> <warning_instructions> <unknown_instructions> <warning_inverse> <critical_inverse> <use_alias> <ignore_unknown> <warning_time>]`{ .cli-optional }  
Add plug-in module to agent
{: #create_plugin_module .cli-option }

**`--get_module_group`** `[<module_group_name>]`{ .cli-optional }  
Dysplay all module groups
{: #get_module_group .cli-option }

**`--create_module_group`** `<module_group_name>`
{: #create_module_group .cli-option }

**`--module_group_synch`** `<server_name1|server_name2|server_name3...>` `[<return_type>]`{ .cli-optional }  
Synchronize metaconsole module groups
{: #module_group_synch .cli-option }

**`--delete_module`** `<module_name> <agent_name>` `[<use_alias>]`{ .cli-optional }  
Delete module from agent
{: #delete_module .cli-option }

**`--data_module`** `<server_name> <agent_name> <module_name> <module_type> <module_new_data>` `[<datetime> <use_alias>]`{ .cli-optional }  
Insert data to module
{: #data_module .cli-option }

**`--get_module_data`** `<agent_name> <module_name> <interval>` `[<csv_separator> <use_alias>]`{ .cli-optional }  
Show the data of a module in the last X seconds (interval) in CSV format
{: #get_module_data .cli-option }

**`--delete_data`** `-m <module_name> <agent_name> | -a <agent_name> | -g <group_name>` `[<use_alias>]`{ .cli-optional }  
Delete historic data of a module, the modules of an agent or the modules of the agents of a group
{: #delete_data .cli-option }

**`--update_module`** `<module_name> <agent_name> <field_to_change> <new_value>` `[<use_alias>]`{ .cli-optional }  
Update a module field
{: #update_module .cli-option }

**`--get_agents_module_current_data`** `<module_name>`  
Get the agent and current data of all the modules with a given name
{: #get_agents_module_current_data .cli-option }

**`--create_network_module_from_component`** `<agent_name> <component_name>` `[<use_alias>]`{ .cli-optional }  
Create a new network module from a network component
{: #create_network_module_from_component .cli-option }

**`--create_network_component`** `<network_component_name> <network_component_group> <network_component_type>` `[<description> <module_interval> <max_value> <min_value> <snmp_community> <id_module_group> <max_timeout> <history_data> <min_warning> <max_warning> <str_warning> <min_critical> <max_critical> <str_critical> <min_ff_event> <post_process> <disabled_types_event> <each_ff> <min_ff_event_normal> <min_ff_event_warning> <min_ff_event_critical>]`{ .cli-optional }  
Create a new network component
{: #create_network_component .cli-option }

**`--create_synthetic`** `<module_name> <synthetic_type> <agent_name> <source_agent1>,<operation>,<source_module1>|<source_agent1>,<source_module1>` `[ <operation>,<fixed_value> | <source agent2>,<operation>,<source_module2> <use_alias>]`{ .cli-optional }  
Create a new Synthetic module
{: #create_synthetic .cli-option }

## Examples

```bash
# create a data module for an agent
pandora_manage /etc/pandora/pandora_server.conf --create_data_module cpu_load generic_data web1 'CPU load'

# write a value into it
pandora_manage /etc/pandora/pandora_server.conf --data_module pandora.local web1 cpu_load generic_data 0.42

# read the last hour of data in CSV
pandora_manage /etc/pandora/pandora_server.conf --get_module_data web1 cpu_load 3600
```

*Generated automatically from `help_screen()` in `pandorafms/pandora_server/util/pandora_manage.pl` (version `8.0NG.805 Build 260915`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make admin-cli-ref`.*
{: .ref-source }
