# Administration CLI command reference

!!! info "Generated, English only"
    This reference is generated from the CLI help screen and is always in English,
    whatever the language of the documentation.

`pandora_manage` is the administration CLI that ships with the server. Every option follows `pandora_manage <path to pandora_server.conf> <option> [parameters]`. This reference lists the options of the binary it was generated from, grouped as its own help groups them. Each page lists its options in compact blocks and closes with a few examples; the values in them are placeholders, not data from a particular installation.

The [guide](../9.11-referencia-completa-del-cli-de-administracion.md) covers syntax, quoting, permissions and when to use this CLI instead of the API.

## Domains

| Domain | Contents | Options |
|---|---|---|
| [Agents and groups](agents.md) | Agents, groups, planned downtimes, clusters, custom fields and the remote configuration files. | 39 |
| [Modules](modules.md) | Modules of every kind, module groups, components and the data written into a module. | 17 |
| [Alerts](alerts.md) | Alert templates, actions and commands, and their assignment to modules. | 20 |
| [Users and profiles](users.md) | Console users, profiles, passwords, two-factor authentication and the advanced ACL. | 14 |
| [Events](events.md) | Events, event comments, filtering and validation. | 8 |
| [Policies](policies.md) | Policies, their modules, alerts, collections and the queue that applies them. | 18 |
| [NetFlow](netflow.md) | NetFlow filters and their assignment to agents. | 1 |
| [Tools](tools.md) | Maintenance commands for the server processes and for the console. | 3 |
| [Setup](setup.md) | Console setup values. | 1 |
| [Tags](tags.md) | Module tags. | 3 |
| [Visual consoles](visual-consoles.md) | Visual consoles, their elements, layouts and the public sharing link. | 6 |
| [GIS](gis.md) | GIS data and maps. | 2 |
| [Servers](servers.md) | Pandora FMS servers and their state. | 1 |
| [SIEM](siem.md) | SIEM rules, sources and alerts. | 1 |
| [Vulnerabilities](vulnerabilities.md) | Vulnerability checks and the local vulnerability database. | 1 |

*Generated automatically from `help_screen()` in `pandorafms/pandora_server/util/pandora_manage.pl` (version `8.0NG.805 Build 260915`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make admin-cli-ref`.*
{: .ref-source }
