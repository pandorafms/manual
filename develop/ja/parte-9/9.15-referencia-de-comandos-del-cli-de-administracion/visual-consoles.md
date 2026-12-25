# Visual consoles

Visual consoles, their elements, layouts and the public sharing link.

## Options

<div class="cli-index" markdown>

- [`--create_visual_console`](#create_visual_console)
- [`--edit_visual_console`](#edit_visual_console)
- [`--delete_visual_console`](#delete_visual_console)
- [`--delete_visual_console_objects`](#delete_visual_console_objects)
- [`--duplicate_visual_console`](#duplicate_visual_console)
- [`--export_json_visual_console`](#export_json_visual_console)

</div>

**`--create_visual_console`** `<name> <background> <width> <height> <group> <mode>` `[<position_to_locate_elements>] [<background_color>] [<elements>]`{ .cli-optional }  
Create a new visual console
{: #create_visual_console .cli-option }

**`--edit_visual_console`** `<id>` `[<name>] [<background>] [<width>] [<height>] [<group>] [<mode>] [<position_to_locate_elements>] [<background_color>] [<elements>]`{ .cli-optional }  
Edit a visual console
{: #edit_visual_console .cli-option }

**`--delete_visual_console`** `<id>`  
Delete a visual console
{: #delete_visual_console .cli-option }

**`--delete_visual_console_objects`** `<id> <mode> <id_mode>`  
Delete a visual console elements
{: #delete_visual_console_objects .cli-option }

**`--duplicate_visual_console`** `<id> <times>` `[<prefix>]`{ .cli-optional }  
Duplicate a visual console
{: #duplicate_visual_console .cli-option }

**`--export_json_visual_console`** `<id>` `[<path>] [<with_element_id>]`{ .cli-optional }  
Creates a json with the visual console elements information
{: #export_json_visual_console .cli-option }

*Generated automatically from `help_screen()` in `pandorafms/pandora_server/util/pandora_manage.pl` (version `8.0NG.805 Build 260915`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make admin-cli-ref`.*
{: .ref-source }
