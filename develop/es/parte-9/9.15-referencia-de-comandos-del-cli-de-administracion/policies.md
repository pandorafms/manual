# Policies

Policies, their modules, alerts, collections and the queue that applies them.

## Options

<div class="cli-index" markdown>

- [`--apply_policy`](#apply_policy)
- [`--apply_all_policies`](#apply_all_policies)
- [`--add_agent_to_policy`](#add_agent_to_policy)
- [`--remove_agent_from_policy`](#remove_agent_from_policy)
- [`--delete_not_policy_modules`](#delete_not_policy_modules)
- [`--disable_policy_alerts`](#disable_policy_alerts)
- [`--create_policy`](#create_policy)
- [`--create_policy_data_module`](#create_policy_data_module)
- [`--create_policy_web_module`](#create_policy_web_module)
- [`--create_policy_network_module`](#create_policy_network_module)
- [`--create_policy_snmp_module`](#create_policy_snmp_module)
- [`--create_policy_plugin_module`](#create_policy_plugin_module)
- [`--create_policy_data_module_from_local_component`](#create_policy_data_module_from_local_component)
- [`--add_collection_to_policy`](#add_collection_to_policy)
- [`--validate_policy_alerts`](#validate_policy_alerts)
- [`--get_policy_modules`](#get_policy_modules)
- [`--get_policies`](#get_policies)
- [`--recreate_collection`](#recreate_collection)

</div>

**`--apply_policy`** `<id_policy>` `[<id_agent> <name(boolean)> <id_server>]`{ .cli-optional }  
Force apply a policy in an agent
{: #apply_policy .cli-option }

**`--apply_all_policies`**  
Force apply to all the policies
{: #apply_all_policies .cli-option }

**`--add_agent_to_policy`** `<agent_name> <policy_name>` `[<use_alias>]`{ .cli-optional }  
Add an agent to a policy
{: #add_agent_to_policy .cli-option }

**`--remove_agent_from_policy`** `<policy_id> <agent_id>`  
Delete an agent to a policy
{: #remove_agent_from_policy .cli-option }

**`--delete_not_policy_modules`**  
Delete all modules without policy from configuration file
{: #delete_not_policy_modules .cli-option }

**`--disable_policy_alerts`** `<policy_name>`  
Disable all the alerts of a policy
{: #disable_policy_alerts .cli-option }

**`--create_policy`** `<policy_name> <group_name> <description>`
{: #create_policy .cli-option }

**`--create_policy_data_module`** `<policy_name> <module_name> <module_type>` `[<description> <module_group> <min> <max> <post_process> <interval> <warning_min> <warning_max> <critical_min> <critical_max> <history_data> <data_configuration> <warning_str> <critical_str> <unknown_events> <ff_threshold> <each_ff> <ff_threshold_normal> <ff_threshold_warning> <ff_threshold_critical> <ff_timeout> <critical_instructions> <warning_instructions> <unknown_instructions> <warning_inverse> <critical_inverse> <ignore_unknown>]`{ .cli-optional }  
Add data server module to policy
{: #create_policy_data_module .cli-option }

**`--create_policy_web_module`** `<policy_name> <module_name> <module_type> [<description> <module_group> <min> <max> <post_process> <interval> <warning_min> <warning_max> <critical_min> <critical_max> <history_data> <retries> <requests> <agent_browser_id> <auth_server> <auth_realm> <data_configuration> <proxy_url> <proxy_auth_login> <proxy_auth_password> <warning_str> <critical_str> <unknown_events> <ff_threshold> <each_ff> <ff_threshold_normal> <ff_threshold_warning> <ff_threshold_critical> <ff_timeout> <warning_inverse> <critical_inverse> <critical_instructions> <warning_instructions> <unknown_instructions> <ignore_unknown>]. The valid data types are web_data, web_proc, web_content_data or web_content_string`  
Add web server module to policy
{: #create_policy_web_module .cli-option }

**`--create_policy_network_module`** `<policy_name> <module_name> <module_type>` `[<module_port> <description> <module_group> <min> <max> <post_process> <interval> <warning_min> <warning_max> <critical_min> <critical_max> <history_data> <ff_threshold> <warning_str> <critical_str> <unknown_events> <each_ff> <ff_threshold_normal> <ff_threshold_warning> <ff_threshold_critical> <critical_instructions> <warning_instructions> <unknown_instructions> <warning_inverse> <critical_inverse> <ignore_unknown>]`{ .cli-optional }  
Add not snmp network module to policy
{: #create_policy_network_module .cli-option }

**`--create_policy_snmp_module`** `<policy_name> <module_name> <module_type> <module_port> <version>` `[<community> <oid> <description> <module_group> <min> <max> <post_process> <interval> <warning_min> <warning_max> <critical_min> <critical_max> <history_data> <snmp3_priv_method> <snmp3_priv_pass> <snmp3_sec_level> <snmp3_auth_method> <snmp3_auth_user> <snmp3_priv_pass> <ff_threshold> <warning_str> <critical_str> <unknown_events> <each_ff> <ff_threshold_normal> <ff_threshold_warning> <ff_threshold_critical> <critical_instructions> <warning_instructions> <unknown_instructions> <warning_inverse> <critical_inverse> <ignore_unknown>]`{ .cli-optional }  
Add snmp network module to policy
{: #create_policy_snmp_module .cli-option }

**`--create_policy_plugin_module`** `<policy_name> <module_name> <module_type> <module_port> <plugin_name> <user> <password> <parameters>` `[<description> <module_group> <min> <max> <post_process> <interval> <warning_min> <warning_max> <critical_min> <critical_max> <history_data> <ff_threshold> <warning_str> <critical_str> <unknown_events> <each_ff> <ff_threshold_normal> <ff_threshold_warning> <ff_threshold_critical> <critical_instructions> <warning_instructions> <unknown_instructions> <warning_inverse> <critical_inverse> <ignore_unknown>]`{ .cli-optional }  
Add plug-in module to policy
{: #create_policy_plugin_module .cli-option }

**`--create_policy_data_module_from_local_component`** `<policy_name> <component_name>`
{: #create_policy_data_module_from_local_component .cli-option }

**`--add_collection_to_policy`** `<policy_name> <collection_name>`
{: #add_collection_to_policy .cli-option }

**`--validate_policy_alerts`** `<policy_name>`  
Validate the alerts of a given policy
{: #validate_policy_alerts .cli-option }

**`--get_policy_modules`** `<policy_name>`  
Get the modules of a policy
{: #get_policy_modules .cli-option }

**`--get_policies`** `[<agent_name> <use_alias>]`{ .cli-optional }  
Get all the policies (without parameters) or the policies of a given agent (agent name as parameter)
{: #get_policies .cli-option }

**`--recreate_collection`** `<collection_id>`  
Recreate the files of a collection
{: #recreate_collection .cli-option }

## Examples

```bash
# apply a policy to one agent
pandora_manage /etc/pandora/pandora_server.conf --apply_policy 7 42

# apply every policy
pandora_manage /etc/pandora/pandora_server.conf --apply_all_policies
```

*Generated automatically from `help_screen()` in `pandorafms/pandora_server/util/pandora_manage.pl` (version `8.0NG.805 Build 260915`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make admin-cli-ref`.*
{: .ref-source }
