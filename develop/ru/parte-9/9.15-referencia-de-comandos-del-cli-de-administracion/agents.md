# Agents and groups

Agents, groups, planned downtimes, clusters, custom fields and the remote configuration files.

## Options

<div class="cli-index" markdown>

- [`--create_agent`](#create_agent)
- [`--update_agent`](#update_agent)
- [`--delete_agent`](#delete_agent)
- [`--disable_group`](#disable_group)
- [`--enable_group`](#enable_group)
- [`--create_group`](#create_group)
- [`--delete_group`](#delete_group)
- [`--update_group`](#update_group)
- [`--stop_downtime`](#stop_downtime)
- [`--create_downtime`](#create_downtime)
- [`--add_item_planned_downtime`](#add_item_planned_downtime)
- [`--get_all_planned_downtimes`](#get_all_planned_downtimes)
- [`--get_planned_downtimes_items`](#get_planned_downtimes_items)
- [`--set_planned_downtimes_deleted`](#set_planned_downtimes_deleted)
- [`--get_module_id`](#get_module_id)
- [`--get_module_custom_id`](#get_module_custom_id)
- [`--set_module_custom_id`](#set_module_custom_id)
- [`--get_agent_group`](#get_agent_group)
- [`--get_agent_group_id`](#get_agent_group_id)
- [`--get_agent_modules`](#get_agent_modules)
- [`--get_agent_status`](#get_agent_status)
- [`--get_agents_id_name_by_alias`](#get_agents_id_name_by_alias)
- [`--get_agents`](#get_agents)
- [`--delete_conf_file`](#delete_conf_file)
- [`--clean_conf_file`](#clean_conf_file)
- [`--get_bad_conf_files`](#get_bad_conf_files)
- [`--locate_agent`](#locate_agent)
- [`--migration_agent_queue`](#migration_agent_queue)
- [`--migration_agent`](#migration_agent)
- [`--new_cluster`](#new_cluster)
- [`--add_cluster_agent`](#add_cluster_agent)
- [`--add_cluster_item`](#add_cluster_item)
- [`--delete_cluster`](#delete_cluster)
- [`--delete_cluster_agent`](#delete_cluster_agent)
- [`--delete_cluster_item`](#delete_cluster_item)
- [`--get_cluster_status`](#get_cluster_status)
- [`--set_disabled_and_standby`](#set_disabled_and_standby)
- [`--reset_agent_counts`](#reset_agent_counts)
- [`--agent_update_custom_fields`](#agent_update_custom_fields)

</div>

**`--create_agent`** `<agent_name> <operating_system> <group> <server_name>` `[<address> <description> <interval> <alias_as_name>]`{ .cli-optional }  
Create agent
{: #create_agent .cli-option }

**`--update_agent`** `<agent_name> <field_to_change> <new_value>` `[<use_alias>]`{ .cli-optional }  
Update an agent field. The fields can be the following: agent_name, address, description, group_name, interval, os_name, disabled (0-1), parent_name, cascade_protection (0-1), icon_path, update_gis_data (0-1), custom_id
{: #update_agent .cli-option }

**`--delete_agent`** `<agent_name>` `[<use_alias>]`{ .cli-optional }  
Delete agent
{: #delete_agent .cli-option }

**`--disable_group`** `<group_name>`  
Disable agents from an entire group
{: #disable_group .cli-option }

**`--enable_group`** `<group_name>`  
Enable agents from an entire group
{: #enable_group .cli-option }

**`--create_group`** `<group_name>` `[<parent_group_name> <icon> <description>]`{ .cli-optional }  
Create an agent group
{: #create_group .cli-option }

**`--delete_group`** `<group_name>`  
Delete an agent group
{: #delete_group .cli-option }

**`--update_group`** `<group_id>` `[<group_name> <parent_group_name> <icon> <description>]`{ .cli-optional }  
Update an agent group
{: #update_group .cli-option }

**`--stop_downtime`** `<downtime_name>`  
Stop a planned downtime
{: #stop_downtime .cli-option }

**`--create_downtime`** `<downtime_name> <description> <date_from> <date_to> <id_group> <monday> <tuesday> <wednesday> <thursday> <friday> <saturday> <sunday> <periodically_time_from> <periodically_time_to> <periodically_day_from> <periodically_day_to> <type_downtime> <type_execution> <type_periodicity> <id_user>`  
Create a planned downtime
{: #create_downtime .cli-option }

**`--add_item_planned_downtime`** `<id_downtime> <id_agente1,id_agente2,id_agente3...id_agenteN> <name_module1,name_module2,name_module3...name_moduleN>`  
Add a items planned downtime
{: #add_item_planned_downtime .cli-option }

**`--get_all_planned_downtimes`** `<name>` `[<id_group> <type_downtime> <type_execution> <type_periodicity>]`{ .cli-optional }  
Get all planned downtime
{: #get_all_planned_downtimes .cli-option }

**`--get_planned_downtimes_items`** `<name>` `[<id_group> <type_downtime> <type_execution> <type_periodicity>]`{ .cli-optional }  
Get all items of planned downtimes
{: #get_planned_downtimes_items .cli-option }

**`--set_planned_downtimes_deleted`** `<name>`  
Deleted a planned downtime
{: #set_planned_downtimes_deleted .cli-option }

**`--get_module_id`** `<agent_id> <module_name>`  
Get the id of an module
{: #get_module_id .cli-option }

**`--get_module_custom_id`** `<agentmodule_id>`  
Get the custom_id of given module
{: #get_module_custom_id .cli-option }

**`--set_module_custom_id`** `<agentmodule_id>` `[<custom_id>]`{ .cli-optional }  
Set (or erase if empty) the custom_id of given module
{: #set_module_custom_id .cli-option }

**`--get_agent_group`** `<agent_name>` `[<use_alias>]`{ .cli-optional }  
Get the group name of an agent
{: #get_agent_group .cli-option }

**`--get_agent_group_id`** `<agent_name>` `[<use_alias>]`{ .cli-optional }  
Get the group ID of an agent
{: #get_agent_group_id .cli-option }

**`--get_agent_modules`** `<agent_name>` `[<use_alias>]`{ .cli-optional }  
Get the modules of an agent
{: #get_agent_modules .cli-option }

**`--get_agent_status`** `<agent_name>` `[<use_alias>]`{ .cli-optional }  
Get the status of an agent
{: #get_agent_status .cli-option }

**`--get_agents_id_name_by_alias`** `<agent_alias>` `[<strict>]`{ .cli-optional }  
List id and alias of agents mathing given alias
{: #get_agents_id_name_by_alias .cli-option }

**`--get_agents`** `[<group_name> <os_name> <status> <max_modules> <filter_substring> <policy_name> <use_alias>]`{ .cli-optional }  
Get list of agents with optative filter parameters
{: #get_agents .cli-option }

**`--delete_conf_file`** `<agent_name>` `[<use_alias>]`{ .cli-optional }  
Delete a local conf of a given agent
{: #delete_conf_file .cli-option }

**`--clean_conf_file`** `<agent_name>` `[<use_alias>]`{ .cli-optional }  
Clean a local conf of a given agent deleting all modules, policies, file collections and comments
{: #clean_conf_file .cli-option }

**`--get_bad_conf_files`**  
Get the files bad configured (without essential tokens)
{: #get_bad_conf_files .cli-option }

**`--locate_agent`** `<agent_name>` `[<use_alias>]`{ .cli-optional }  
Search a agent into of nodes of metaconsole. Only Enterprise.
{: #locate_agent .cli-option }

**`--migration_agent_queue`** `<id_node> <source_node_name> <target_node_name>` `[<db_only>]`{ .cli-optional }  
Migrate agent only metaconsole
{: #migration_agent_queue .cli-option }

**`--migration_agent`** `<id_node>`  
Is migrating the agent only metaconsole
{: #migration_agent .cli-option }

**`--new_cluster`** `<cluster_name> <cluster_type> <description> <group_id>`  
Creating a new cluster
{: #new_cluster .cli-option }

**`--add_cluster_agent`** `<json_data:[{"id":5,"id_agent":2},{"id":5,"id_agent":3}]>`  
Adding agent to cluster
{: #add_cluster_agent .cli-option }

**`--add_cluster_item`** `<json_data:[{"name":"Swap_Used","id_cluster":5,"type":"AA","critical_limit":80,"warning_limit":60},{"name":"TCP_Connections","id_cluster":5,"type":"AA","critical_limit":80,"warning_limit":60}]>`  
Adding item to cluster
{: #add_cluster_item .cli-option }

**`--delete_cluster`** `<id_cluster>`  
Deleting cluster
{: #delete_cluster .cli-option }

**`--delete_cluster_agent`** `<id_agent> <id_cluster>`  
Deleting cluster agent
{: #delete_cluster_agent .cli-option }

**`--delete_cluster_item`** `<id_item>`  
Deleting cluster item
{: #delete_cluster_item .cli-option }

**`--get_cluster_status`** `<id_cluster>`  
Getting cluster status
{: #get_cluster_status .cli-option }

**`--set_disabled_and_standby`** `<id_agent> <id_node> <value>`  
Overwrite and disable and standby status
{: #set_disabled_and_standby .cli-option }

**`--reset_agent_counts`** `<id_agent>`  
Resets module counts and alert counts in the agents
{: #reset_agent_counts .cli-option }

**`--agent_update_custom_fields`** `<id_agent> <type_field> <field_to_change> <new_value>`  
Update an agent custom field. The fields can be the following: Serial number, Department ... and types can be 0 text and 1 combo
{: #agent_update_custom_fields .cli-option }

## Examples

```bash
# create a group inside another one
pandora_manage /etc/pandora/pandora_server.conf --create_group 'Virtual servers' 'Servers'

# create an agent in that group
pandora_manage /etc/pandora/pandora_server.conf --create_agent web1 Linux 'Virtual servers' pandora.local 10.0.0.5 'Web front end'

# list the agents of a group
pandora_manage /etc/pandora/pandora_server.conf --get_agents 'Virtual servers'
```

*Generated automatically from `help_screen()` in `pandorafms/pandora_server/util/pandora_manage.pl` (version `8.0NG.805 Build 260915`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make admin-cli-ref`.*
{: .ref-source }
