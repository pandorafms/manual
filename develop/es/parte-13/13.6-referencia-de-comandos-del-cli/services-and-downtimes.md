# Services and scheduled downtimes

Services with their elements, and the scheduled downtimes that cover agents and modules.

## Entities

<div class="tabla-entidades" markdown>

| Entity | Summary | Commands |
|---|---|---|
| [`service`](#service) | Services | 10 |
| [`scheduled-downtime`](#scheduled-downtime) | Scheduled downtimes | 5 |
| [`scheduled-downtime-agent`](#scheduled-downtime-agent) | Agents included in a scheduled downtime | 5 |
| [`scheduled-downtime-module`](#scheduled-downtime-module) | Modules included in a scheduled downtime | 4 |

</div>

### service { .cli-entity }

Services

Aliases: `services`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `service list` | <span class="api-method api-post">POST</span> | `/service/list` |
| `service get <idService>` | <span class="api-method api-get">GET</span> | `/service/{idService}` |
| `service create` | <span class="api-method api-post">POST</span> | `/service` |
| `service update <idService>` | <span class="api-method api-put">PUT</span> | `/service/{idService}` |
| `service delete <idService>` | <span class="api-method api-delete">DELETE</span> | `/service/{idService}` |
| `service element list <idService>` | <span class="api-method api-post">POST</span> | `/service/{idService}/element/list` |
| `service element get <idService> <idServiceElement>` | <span class="api-method api-get">GET</span> | `/service/{idService}/element/{idServiceElement}` |
| `service element add <idService>` | <span class="api-method api-post">POST</span> | `/service/{idService}/element` |
| `service element update <idService> <idServiceElement>` | <span class="api-method api-put">PUT</span> | `/service/{idService}/element/{idServiceElement}` |
| `service element remove <idService> <idServiceElement>` | <span class="api-method api-delete">DELETE</span> | `/service/{idService}/element/{idServiceElement}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (18)"
    `asynchronous`, `autoCalculate`, `cascadeProtection`, `cpsInhibit`, `critical`, `description`, `evaluateSla`, `idGroup`, `idService`, `isFavourite`, `name`, `quiet`, `serviceInterval`, `slaInterval`, `status`, `unknownAsCritical`, `utimestamp`, `warning`

    `--filter` additionally accepts every other field of the entity (38 in total).

**Notes**

- `service element add` — --set does not parse object or array literals: --set rules='{"agentGroup":2}' is sent as a string. An element with rules needs --from-file. Plain array fields use a repeated --set key=value.

### scheduled-downtime { .cli-entity }

Scheduled downtimes

Aliases: `scheduled-downtimes`, `downtime`, `downtimes`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `scheduled-downtime list` | <span class="api-method api-post">POST</span> | `/scheduledDowntime/list` |
| `scheduled-downtime get <idScheduledDowntime>` | <span class="api-method api-get">GET</span> | `/scheduledDowntime/{idScheduledDowntime}` |
| `scheduled-downtime create` | <span class="api-method api-post">POST</span> | `/scheduledDowntime` |
| `scheduled-downtime update <idScheduledDowntime>` | <span class="api-method api-put">PUT</span> | `/scheduledDowntime/{idScheduledDowntime}` |
| `scheduled-downtime delete <idScheduledDowntime>` | <span class="api-method api-delete">DELETE</span> | `/scheduledDowntime/{idScheduledDowntime}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (27)"
    `creationDate`, `cronIntervalFrom`, `cronIntervalTo`, `dateFrom`, `dateTo`, `description`, `executed`, `expirationDate`, `friday`, `idGroup`, `idScheduledDowntime`, `idUser`, `monday`, `name`, `onlyAlerts`, `periodicallyDayFrom`, `periodicallyDayTo`, `periodicallyTimeFrom`, `periodicallyTimeTo`, `saturday`, `sunday`, `thursday`, `tuesday`, `typeDowntime`, `typeExecution`, `typePeriodicity`, `wednesday`

    `--filter` additionally accepts every other field of the entity (36 in total).

### scheduled-downtime-agent { .cli-entity }

Agents included in a scheduled downtime

Aliases: `scheduled-downtime-agents`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `scheduled-downtime-agent list <idScheduledDowntime>` | <span class="api-method api-post">POST</span> | `/scheduledDowntime/{idScheduledDowntime}/agent/list` |
| `scheduled-downtime-agent get <idScheduledDowntime> <idScheduledDowntimeAgent>` | <span class="api-method api-get">GET</span> | `/scheduledDowntime/{idScheduledDowntime}/agent/{idScheduledDowntimeAgent}` |
| `scheduled-downtime-agent create <idScheduledDowntime>` | <span class="api-method api-post">POST</span> | `/scheduledDowntime/{idScheduledDowntime}/agent` |
| `scheduled-downtime-agent update <idScheduledDowntime> <idScheduledDowntimeAgent>` | <span class="api-method api-put">PUT</span> | `/scheduledDowntime/{idScheduledDowntime}/agent/{idScheduledDowntimeAgent}` |
| `scheduled-downtime-agent delete <idScheduledDowntime> <idScheduledDowntimeAgent>` | <span class="api-method api-delete">DELETE</span> | `/scheduledDowntime/{idScheduledDowntime}/agent/{idScheduledDowntimeAgent}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (5)"
    `allModules`, `idAgent`, `idScheduledDowntime`, `idScheduledDowntimeAgent`, `manuallyDisabled`

    `--filter` additionally accepts every other field of the entity (10 in total).

### scheduled-downtime-module { .cli-entity }

Modules included in a scheduled downtime

Aliases: `scheduled-downtime-modules`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `scheduled-downtime-module list <idScheduledDowntime>` | <span class="api-method api-post">POST</span> | `/scheduledDowntime/{idScheduledDowntime}/module/list` |
| `scheduled-downtime-module get <idScheduledDowntime> <idScheduledDowntimeModule>` | <span class="api-method api-get">GET</span> | `/scheduledDowntime/{idScheduledDowntime}/module/{idScheduledDowntimeModule}` |
| `scheduled-downtime-module create <idScheduledDowntime>` | <span class="api-method api-post">POST</span> | `/scheduledDowntime/{idScheduledDowntime}/module` |
| `scheduled-downtime-module delete <idScheduledDowntime> <idScheduledDowntimeModule>` | <span class="api-method api-delete">DELETE</span> | `/scheduledDowntime/{idScheduledDowntime}/module/{idScheduledDowntimeModule}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (4)"
    `idAgent`, `idAgentModule`, `idScheduledDowntime`, `idScheduledDowntimeModule`

    `--filter` additionally accepts every other field of the entity (9 in total).

*Generated automatically from `pandora-cli docs` (version `0.9.0`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make cli-ref`.*
{: .ref-source }
