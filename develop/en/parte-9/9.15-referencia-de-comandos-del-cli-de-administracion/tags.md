# Tags

Module tags.

## Options

**`--create_tag`** `<tag_name> <tag_description>` `[<tag_url>] [<tag_email>]`{ .cli-optional }  
Create a new tag
{: #create_tag .cli-option }

**`--add_tag_to_user_profile`** `<user_id> <tag_name> <group_name> <profile_name>`  
Add a tag to the given user profile
{: #add_tag_to_user_profile .cli-option }

**`--add_tag_to_module`** `<agent_name> <module_name> <tag_name>`  
Add a tag to the given module
{: #add_tag_to_module .cli-option }

## Examples

```bash
# create a tag
pandora_manage /etc/pandora/pandora_server.conf --create_tag production 'Production servers'

# attach it to a module
pandora_manage /etc/pandora/pandora_server.conf --add_tag_to_module web1 cpu_load production
```

*Generated automatically from `help_screen()` in `pandorafms/pandora_server/util/pandora_manage.pl` (version `8.0NG.805 Build 260915`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make admin-cli-ref`.*
{: .ref-source }
