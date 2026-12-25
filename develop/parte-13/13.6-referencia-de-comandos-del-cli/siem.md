# SIEM

SIEM events and decoded logs, the groups that organise them, and the rules that process them.

## Entities

<div class="tabla-entidades" markdown>

| Entity | Summary | Commands |
|---|---|---|
| [`siem-event`](#siem-event) | SIEM events the user is authorized to see | 3 |
| [`siem-log`](#siem-log) | Decoded SIEM logs the user is authorized to see | 3 |
| [`siem-group`](#siem-group) | SIEM groups | 5 |
| [`siem-rule`](#siem-rule) | SIEM rules | 9 |

</div>

### siem-event { .cli-entity }

SIEM events the user is authorized to see

Read-only. The filter body fields are startDate and endDate (paired UTC dates; the last 24 hours by default), level, severity, status, idRule, decoder, type, idGroup, recursiveGroups, idAgent, agentName, search, eventId, mitre, customFields and serverId, sent with --set or --from-file.

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `siem-event list` | <span class="api-method api-post">POST</span> | `/siem/event/list` |
| `siem-event get <idEvent>` | <span class="api-method api-get">GET</span> | `/siem/event/{idEvent}` |
| `siem-event aggregate` | <span class="api-method api-post">POST</span> | `/siem/event/aggregate` |

</div>

**Notes**

- `siem-event aggregate` — groupBy is required. It accepts the same filter fields as `siem-event list`.

### siem-log { .cli-entity }

Decoded SIEM logs the user is authorized to see

Read-only. Decoded logs, not raw logs and not SIEM events. The filter body fields are
startDate and endDate (paired UTC dates; the last 24 hours by default), page, sizePage,
order, search, decoder, type, programName, agentName, idAgent, fields and serverId, sent
with --set or --from-file. Metaconsole requires serverId on every command; a node rejects
it. A missing, deleted or non-visible id answers 404, and an id matching several visible
logs answers 409.

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `siem-log list` | <span class="api-method api-post">POST</span> | `/siem/log/list` |
| `siem-log get <idLog>` | <span class="api-method api-get">GET</span> | `/siem/log/{idLog}` |
| `siem-log aggregate` | <span class="api-method api-post">POST</span> | `/siem/log/aggregate` |

</div>

**Notes**

- `siem-log aggregate` — groupBy is required and accepts decoder, agentName, type or programName. It accepts size and the same filter fields as `siem-log list`.

### siem-group { .cli-entity }

SIEM groups

Aliases: `siem-groups`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `siem-group list` | <span class="api-method api-post">POST</span> | `/siem/group/list` |
| `siem-group get <idSiemGroup>` | <span class="api-method api-get">GET</span> | `/siem/group/{idSiemGroup}` |
| `siem-group create` | <span class="api-method api-post">POST</span> | `/siem/group` |
| `siem-group update <idSiemGroup>` | <span class="api-method api-put">PUT</span> | `/siem/group/{idSiemGroup}` |
| `siem-group delete <idSiemGroup>` | <span class="api-method api-delete">DELETE</span> | `/siem/group/{idSiemGroup}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (2)"
    `id`, `name`

    `--filter` additionally accepts every other field of the entity (5 in total).

### siem-rule { .cli-entity }

SIEM rules

Aliases: `siem-rules`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `siem-rule list` | <span class="api-method api-post">POST</span> | `/siem/rule/list` |
| `siem-rule get <idRule>` | <span class="api-method api-get">GET</span> | `/siem/rule/{idRule}` |
| `siem-rule create` | <span class="api-method api-post">POST</span> | `/siem/rule` |
| `siem-rule update <idRule>` | <span class="api-method api-put">PUT</span> | `/siem/rule/{idRule}` |
| `siem-rule delete <idRule>` | <span class="api-method api-delete">DELETE</span> | `/siem/rule/{idRule}` |
| `siem-rule group list <idRule>` | <span class="api-method api-post">POST</span> | `/siem/rule/{idRule}/group/list` |
| `siem-rule group add <idRule>` | <span class="api-method api-post">POST</span> | `/siem/rule/{idRule}/group` |
| `siem-rule group remove <idRule> <idGroup>` | <span class="api-method api-delete">DELETE</span> | `/siem/rule/{idRule}/group/{idGroup}` |
| `siem-rule reload` | <span class="api-method api-put">PUT</span> | `/siem/rules-reload` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (35)"
    `active`, `category`, `decodedAs`, `description`, `differentField`, `differentId`, `dynamicField`, `enabled`, `field`, `frequency`, `id`, `idServer`, `ifFts`, `ifGroup`, `ifLevel`, `ifMatchedGroup`, `ifMatchedSid`, `ifSid`, `ignore`, `info`, `infoType`, `level`, `match`, `maxsize`, `mitre`, `noalert`, `overwrite`, `programName`, `sameField`, `sameId`, `serverManaged`, `timeFrom`, `timeTo`, `timeframe`, `weekdate`

    `--filter` additionally accepts every other field of the entity (38 in total).

**Notes**

- `siem-rule reload` — An action verb with no id, outside the convention.

*Generated automatically from `pandora-cli docs` (version `0.9.0`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make cli-ref`.*
{: .ref-source }
