# Users and profiles

Console users, profiles, passwords, two-factor authentication and the advanced ACL.

## Options

<div class="cli-index" markdown>

- [`--create_user`](#create_user)
- [`--delete_user`](#delete_user)
- [`--update_user`](#update_user)
- [`--enable_user`](#enable_user)
- [`--disable_user`](#disable_user)
- [`--unlock_user`](#unlock_user)
- [`--add_profile`](#add_profile)
- [`--delete_profile`](#delete_profile)
- [`--add_profile_to_user`](#add_profile_to_user)
- [`--create_profile`](#create_profile)
- [`--update_profile`](#update_profile)
- [`--disable_eacl`](#disable_eacl)
- [`--enable_eacl`](#enable_eacl)
- [`--disable_double_auth`](#disable_double_auth)

</div>

**`--create_user`** `<user_name> <user_password> <is_admin>` `[<comments>]`{ .cli-optional }  
Create user
{: #create_user .cli-option }

**`--delete_user`** `<user_name>`  
Delete user
{: #delete_user .cli-option }

**`--update_user`** `<user_id> <field_to_change> <new_value>`  
Update a user field. The fields can be the following: email, phone, is_admin (0-1), language, id_skin, comments, fullname, password
{: #update_user .cli-option }

**`--enable_user`** `<user_id>`  
Enable a given user
{: #enable_user .cli-option }

**`--disable_user`** `<user_id>`  
Disable a given user
{: #disable_user .cli-option }

**`--unlock_user`** `<user_id>`  
Unlock a given user
{: #unlock_user .cli-option }

**`--add_profile`** `<user_name> <profile_name> <group_name>`  
Add perfil to user
{: #add_profile .cli-option }

**`--delete_profile`** `<user_name> <profile_name> <group_name>`  
Delete perfil from user
{: #delete_profile .cli-option }

**`--add_profile_to_user`** `<user_id> <profile_name>` `[<group_name>]`{ .cli-optional }  
Add a profile in group to a user
{: #add_profile_to_user .cli-option }

**`--create_profile`** `<profile_name> <agent_view> <agent_edit> <agent_disable> <alert_edit> <alert_management> <user_management> <db_management> <event_view> <event_edit> <event_management> <report_view> <report_edit> <report_management> <map_view> <map_edit> <map_management> <vconsole_view> <vconsole_edit> <vconsole_management> <pandora_management>`  
Create profile
{: #create_profile .cli-option }

**`--update_profile`** `<profile_name> <agent_view> <agent_edit> <agent_disable> <alert_edit> <alert_management> <user_management> <db_management> <event_view> <event_edit> <event_management> <report_view> <report_edit> <report_management> <map_view> <map_edit> <map_management> <vconsole_view> <vconsole_edit> <vconsole_management> <pandora_management>`  
Modify profile
{: #update_profile .cli-option }

**`--disable_eacl`**  
Disable enterprise ACL system
{: #disable_eacl .cli-option }

**`--enable_eacl`**  
Enable enterprise ACL system
{: #enable_eacl .cli-option }

**`--disable_double_auth`** `<user_name>`  
Disable the double authentication for the specified user
{: #disable_double_auth .cli-option }

## Examples

```bash
# create a regular user
pandora_manage /etc/pandora/pandora_server.conf --create_user jdoe 'long-password' 0 'Operations team'

# assign a profile so the user can log in
pandora_manage /etc/pandora/pandora_server.conf --add_profile_to_user jdoe 'Operator'

# unlock a user blocked by failed attempts
pandora_manage /etc/pandora/pandora_server.conf --unlock_user jdoe
```

*Generated automatically from `help_screen()` in `pandorafms/pandora_server/util/pandora_manage.pl` (version `8.0NG.805 Build 260915`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make admin-cli-ref`.*
{: .ref-source }
