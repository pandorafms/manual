# pandora-cli command reference

!!! info "Generated, English only"
    This reference is generated from the CLI binary and is always in English,
    whatever the language of the documentation.

`pandora-cli` is the command-line client of the API v2. Every command follows `pandora-cli <entity> <verb> [arguments] [flags]`. This reference lists the entities and commands of the build it was generated from; run `pandora-cli <command> --help` for the flags of one command, and `pandora-cli docs` to print the same reference from the installed binary.

The [guide](../13.5-cli-de-la-api-v2-pandora-cli.md) covers credentials and contexts, the output, the filters and the limits of the API; this reference only lists the command surface.

## Domains

| Domain | Contents | Entities |
|---|---|---|
| [Agents and modules](agents.md) | Monitoring agents with their custom fields and extended data, the modules of each agent, and the data pushed into the console. | 13 |
| [Alerts and events](alerts-and-events.md) | Alert definitions, actions, templates, commands, calendars and queues, the alert firing history, and the events they produce. | 14 |
| [Users and access](users-and-access.md) | Console users with their profile assignments and two-factor settings, ACL profiles, API tokens and console sessions, and the audit trail. | 4 |
| [Inventory and groups](inventory-and-groups.md) | Agent groups and tags, and the local and network components used to define modules. | 5 |
| [Policies and collections](policies-and-collections.md) | Monitoring policies with their children, queue and links, and the file collections distributed to agents. | 2 |
| [Reports and visual consoles](reports-and-consoles.md) | Report designs, pages, widgets, templates and data sources, plus graphs, dashboards and dashboard widgets. | 13 |
| [Services and scheduled downtimes](services-and-downtimes.md) | Services with their elements, and the scheduled downtimes that cover agents and modules. | 4 |
| [Servers and system](system.md) | Pandora FMS servers and their status, system values and counters, bulk operations, data translations, and the vulnerabilities and patches reported by agents. | 7 |
| [SIEM](siem.md) | SIEM events and decoded logs, the groups that organise them, and the rules that process them. | 4 |
| [Pandora AI](ai.md) | The audit of the Pandora AI conversations, its scheduled tasks and the notifications they send. | 3 |
| [Notifications and e-mail](notifications.md) | Console notifications with their sources and per-user preferences, and the console mail transport. | 2 |
| [Network Configuration Manager](ncm.md) | Network configuration management: the agents under management, their firmware, scripts, templates and vendors. | 1 |
| [RMM](rmm.md) | Remote monitoring and management: agents, scripts, resources, routines, schedules, batch jobs and their queues. | 1 |
| [ITSM and logs](itsm-and-logs.md) | The Pandora ITSM inventory, and the logs the console retains for the agents. | 2 |

*Generated automatically from `pandora-cli docs` (version `0.9.0`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make cli-ref`.*
{: .ref-source }
