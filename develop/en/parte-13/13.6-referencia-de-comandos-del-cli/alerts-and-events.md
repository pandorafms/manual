# Alerts and events

Alert definitions, actions, templates, commands, calendars and queues, the alert firing history, and the events they produce.

## Entities

<div class="tabla-entidades" markdown>

| Entity | Summary | Commands |
|---|---|---|
| [`alert`](#alert) | Alert counters | 1 |
| [`alert-action`](#alert-action) | Alert actions | 6 |
| [`alert-calendar`](#alert-calendar) | Alert calendars | 5 |
| [`alert-command`](#alert-command) | Alert commands | 6 |
| [`alert-execution-queue`](#alert-execution-queue) | Alert executions waiting in the queue | 2 |
| [`alert-special-day`](#alert-special-day) | Special days of an alert calendar | 5 |
| [`alert-template`](#alert-template) | Alert templates | 6 |
| [`fired-alert`](#fired-alert) | Alert fired history | 2 |
| [`event`](#event) | Monitoring events | 18 |
| [`event-alert`](#event-alert) | Event alerts | 5 |
| [`event-alert-action`](#event-alert-action) | Actions of an event alert | 5 |
| [`event-alert-rule`](#event-alert-rule) | Rules that trigger an event alert | 5 |
| [`event-filter`](#event-filter) | Saved event filters | 5 |
| [`event-tag`](#event-tag) | Event tags | 5 |

</div>

### alert { .cli-entity }

Alert counters

Only the counters live here; alert actions, commands, templates and calendars are the alert-* entities.

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `alert summary` | <span class="api-method api-get">GET</span> | `/alert/summary` |

</div>

### alert-action { .cli-entity }

Alert actions

Holds action DEFINITIONS (what to do when an alert fires: execute a
command, send an email, run a script) and their configuration, not
whether an alert has actually fired. For the firing history see
alert-fired; for alerts assigned to a module see module-alert, and for
the actions a module alert fired see module-alert-action.

Aliases: `alert-actions`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `alert-action list` | <span class="api-method api-post">POST</span> | `/alert/action/list` |
| `alert-action get <idAlertAction>` | <span class="api-method api-get">GET</span> | `/alert/action/{idAlertAction}` |
| `alert-action create` | <span class="api-method api-post">POST</span> | `/alert/action` |
| `alert-action update <idAlertAction>` | <span class="api-method api-put">PUT</span> | `/alert/action/{idAlertAction}` |
| `alert-action delete <idAlertAction>` | <span class="api-method api-delete">DELETE</span> | `/alert/action/{idAlertAction}` |
| `alert-action copy <idAlertAction>` | <span class="api-method api-post">POST</span> | `/alert/action/{idAlertAction}/copy` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (7)"
    `actionThreshold`, `createWorkunitInItsm`, `idAlertAction`, `idAlertCommand`, `idGroup`, `isDefault`, `name`

    `--filter` additionally accepts every other field of the entity (14 in total).

### alert-calendar { .cli-entity }

Alert calendars

Aliases: `alert-calendars`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `alert-calendar list` | <span class="api-method api-post">POST</span> | `/alert/calendar/list` |
| `alert-calendar get <idAlertCalendar>` | <span class="api-method api-get">GET</span> | `/alert/calendar/{idAlertCalendar}` |
| `alert-calendar create` | <span class="api-method api-post">POST</span> | `/alert/calendar` |
| `alert-calendar update <idAlertCalendar>` | <span class="api-method api-put">PUT</span> | `/alert/calendar/{idAlertCalendar}` |
| `alert-calendar delete <idAlertCalendar>` | <span class="api-method api-delete">DELETE</span> | `/alert/calendar/{idAlertCalendar}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (4)"
    `description`, `idAlertCalendar`, `idGroup`, `name`

    `--filter` additionally accepts every other field of the entity (9 in total).

### alert-command { .cli-entity }

Alert commands

Aliases: `alert-commands`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `alert-command list` | <span class="api-method api-post">POST</span> | `/alert/command/list` |
| `alert-command get <idAlertCommand>` | <span class="api-method api-get">GET</span> | `/alert/command/{idAlertCommand}` |
| `alert-command create` | <span class="api-method api-post">POST</span> | `/alert/command` |
| `alert-command update <idAlertCommand>` | <span class="api-method api-put">PUT</span> | `/alert/command/{idAlertCommand}` |
| `alert-command delete <idAlertCommand>` | <span class="api-method api-delete">DELETE</span> | `/alert/command/{idAlertCommand}` |
| `alert-command copy <idAlertCommand>` | <span class="api-method api-post">POST</span> | `/alert/command/{idAlertCommand}/copy` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (5)"
    `description`, `idAlertCommand`, `idGroup`, `internal`, `name`

    `--filter` additionally accepts every other field of the entity (14 in total).

**Notes**

- `alert-command copy` — The specification declares no request body for this copy.

### alert-execution-queue { .cli-entity }

Alert executions waiting in the queue

Aliases: `alert-execution-queues`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `alert-execution-queue list` | <span class="api-method api-post">POST</span> | `/alert/executionQueue/list` |
| `alert-execution-queue get <idAlertExecutionQueue>` | <span class="api-method api-get">GET</span> | `/alert/executionQueue/{idAlertExecutionQueue}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (3)"
    `data`, `idAlertExecutionQueue`, `utimestamp`

    `--filter` additionally accepts every other field of the entity (9 in total).

### alert-special-day { .cli-entity }

Special days of an alert calendar

Aliases: `alert-special-days`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `alert-special-day list <idAlertCalendar>` | <span class="api-method api-post">POST</span> | `/alert/calendar/{idAlertCalendar}/special-day/list` |
| `alert-special-day get <idAlertCalendar> <idAlertSpecialDay>` | <span class="api-method api-get">GET</span> | `/alert/calendar/{idAlertCalendar}/special-day/{idAlertSpecialDay}` |
| `alert-special-day create <idAlertCalendar>` | <span class="api-method api-post">POST</span> | `/alert/calendar/{idAlertCalendar}/special-day` |
| `alert-special-day update <idAlertCalendar> <idAlertSpecialDay>` | <span class="api-method api-put">PUT</span> | `/alert/calendar/{idAlertCalendar}/special-day/{idAlertSpecialDay}` |
| `alert-special-day delete <idAlertCalendar> <idAlertSpecialDay>` | <span class="api-method api-delete">DELETE</span> | `/alert/calendar/{idAlertCalendar}/special-day/{idAlertSpecialDay}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (6)"
    `date`, `dayCode`, `description`, `idAlertCalendar`, `idAlertSpecialDay`, `idGroup`

    `--filter` additionally accepts every other field of the entity (10 in total).

### alert-template { .cli-entity }

Alert templates

Aliases: `alert-templates`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `alert-template list` | <span class="api-method api-post">POST</span> | `/alert/template/list` |
| `alert-template get <idAlertTemplate>` | <span class="api-method api-get">GET</span> | `/alert/template/{idAlertTemplate}` |
| `alert-template create` | <span class="api-method api-post">POST</span> | `/alert/template` |
| `alert-template update <idAlertTemplate>` | <span class="api-method api-put">PUT</span> | `/alert/template/{idAlertTemplate}` |
| `alert-template delete <idAlertTemplate>` | <span class="api-method api-delete">DELETE</span> | `/alert/template/{idAlertTemplate}` |
| `alert-template copy <idAlertTemplate>` | <span class="api-method api-post">POST</span> | `/alert/template/{idAlertTemplate}/copy` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (19)"
    `condition`, `description`, `idAlertAction`, `idAlertTemplate`, `idGroup`, `isInternal`, `matchesValue`, `mathFunction`, `maxAlerts`, `maxValue`, `minAlerts`, `minValue`, `name`, `priority`, `timeThreshold`, `timeWindow`, `type`, `value`, `wizardLevel`

    `--filter` additionally accepts every other field of the entity (41 in total).

### fired-alert { .cli-entity }

Alert fired history

Read-only history of the alerts that actually fired, one row per firing, served by
/alert/fired. It holds no alert definitions: see alert-action, alert-template and
module-alert for those.

Rows whose alert assignment no longer exists are not listed, cannot be authorized and answer
404 on get. On a metaconsole serverId is required and selects one node; calls are not
aggregated.

Aliases: `fired-alerts`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `fired-alert list` | <span class="api-method api-post">POST</span> | `/alert/fired/list` |
| `fired-alert get <idAlertFired>` | <span class="api-method api-get">GET</span> | `/alert/fired/{idAlertFired}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (6)"
    `idAgentModuleAlert`, `idAlertFired`, `recovered`, `recoveryType`, `recoveryUtimestamp`, `utimestamp`

    `--filter` additionally accepts every other field of the entity (13 in total).

### event { .cli-entity }

Monitoring events

Aliases: `events`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `event list` | <span class="api-method api-post">POST</span> | `/event/list` |
| `event get <idEvent>` | <span class="api-method api-get">GET</span> | `/event/{idEvent}` |
| `event create` | <span class="api-method api-post">POST</span> | `/event` |
| `event update <idEvent>` | <span class="api-method api-put">PUT</span> | `/event/{idEvent}` |
| `event delete <idEvent>` | <span class="api-method api-delete">DELETE</span> | `/event/{idEvent}` |
| `event bulk-create` | <span class="api-method api-post">POST</span> | `/events` |
| `event comment list <idEvent>` | <span class="api-method api-post">POST</span> | `/event/{idEvent}/comment/list` |
| `event comment get <idEvent> <idComment>` | <span class="api-method api-get">GET</span> | `/event/{idEvent}/comment/{idComment}` |
| `event comment add <idEvent>` | <span class="api-method api-post">POST</span> | `/event/{idEvent}/comment` |
| `event comment update <idEvent> <idComment>` | <span class="api-method api-put">PUT</span> | `/event/{idEvent}/comment/{idComment}` |
| `event comment delete <idEvent> <idComment>` | <span class="api-method api-delete">DELETE</span> | `/event/{idEvent}/comment/{idComment}` |
| `event lifetime list <idEvent>` | <span class="api-method api-post">POST</span> | `/event/{idEvent}/lifetime/list` |
| `event lifetime get <idEvent> <idLifetime>` | <span class="api-method api-get">GET</span> | `/event/{idEvent}/lifetime/{idLifetime}` |
| `event tag list <idEvent>` | <span class="api-method api-post">POST</span> | `/event/{idEvent}/tag/list` |
| `event tag get <idEvent> <idEventTagRelation>` | <span class="api-method api-get">GET</span> | `/event/{idEvent}/tag/{idEventTagRelation}` |
| `event tag assign <idEvent> <idEventTag>` | <span class="api-method api-post">POST</span> | `/event/{idEvent}/tag/{idEventTag}` |
| `event tag remove <idEvent> <idEventTagRelation>` | <span class="api-method api-delete">DELETE</span> | `/event/{idEvent}/tag/{idEventTagRelation}` |
| `event summary` | <span class="api-method api-get">GET</span> | `/event/summary` |

</div>

**Notes**

- `event bulk-create` — A bulk create on a plural path, outside the verb convention.
- `event tag assign` — The second id is the payload, not a body. Outside the verb convention.
- `event summary` — Takes an optional event filter (--set severity=4, --set idGroup=0...) in the request body of a GET. Without any filter, or without a date range, it covers the last 8 hours. On a metaconsole, target a node with --set serverId=<id>; the value travels in the filter body as an array, exactly as in event list.

### event-alert { .cli-entity }

Event alerts

Aliases: `event-alerts`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `event-alert list` | <span class="api-method api-post">POST</span> | `/alert/event/list` |
| `event-alert get <idEventAlert>` | <span class="api-method api-get">GET</span> | `/alert/event/{idEventAlert}` |
| `event-alert create` | <span class="api-method api-post">POST</span> | `/alert/event` |
| `event-alert update <idEventAlert>` | <span class="api-method api-put">PUT</span> | `/alert/event/{idEventAlert}` |
| `event-alert delete <idEventAlert>` | <span class="api-method api-delete">DELETE</span> | `/alert/event/{idEventAlert}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (25)"
    `description`, `disableEvent`, `disabled`, `forceExecution`, `groupBy`, `idEventAlert`, `idGroup`, `idTemplateConditions`, `idTemplateFields`, `internalCounter`, `lastEvaluation`, `lastFired`, `lastReference`, `maxAlerts`, `minAlerts`, `mode`, `name`, `order`, `poolOccurrences`, `priority`, `recoveryNotify`, `specialDays`, `standby`, `timeThreshold`, `timesFired`

    `--filter` additionally accepts every other field of the entity (34 in total).

### event-alert-action { .cli-entity }

Actions of an event alert

Aliases: `event-alert-actions`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `event-alert-action list <idEventAlert>` | <span class="api-method api-post">POST</span> | `/alert/event/{idEventAlert}/action/list` |
| `event-alert-action get <idEventAlert> <idEventAlertAction>` | <span class="api-method api-get">GET</span> | `/alert/event/{idEventAlert}/action/{idEventAlertAction}` |
| `event-alert-action create <idEventAlert>` | <span class="api-method api-post">POST</span> | `/alert/event/{idEventAlert}/action` |
| `event-alert-action update <idEventAlert> <idEventAlertAction>` | <span class="api-method api-put">PUT</span> | `/alert/event/{idEventAlert}/action/{idEventAlertAction}` |
| `event-alert-action delete <idEventAlert> <idEventAlertAction>` | <span class="api-method api-delete">DELETE</span> | `/alert/event/{idEventAlert}/action/{idEventAlertAction}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (7)"
    `firesMax`, `firesMin`, `idAlertAction`, `idEventAlert`, `idEventAlertAction`, `lastExecution`, `moduleActionThreshold`

    `--filter` additionally accepts every other field of the entity (11 in total).

### event-alert-rule { .cli-entity }

Rules that trigger an event alert

Aliases: `event-alert-rules`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `event-alert-rule list <idEventAlert>` | <span class="api-method api-post">POST</span> | `/alert/event/{idEventAlert}/rule/list` |
| `event-alert-rule get <idEventAlert> <idEventRule>` | <span class="api-method api-get">GET</span> | `/alert/event/{idEventAlert}/rule/{idEventRule}` |
| `event-alert-rule create <idEventAlert>` | <span class="api-method api-post">POST</span> | `/alert/event/{idEventAlert}/rule` |
| `event-alert-rule update <idEventAlert> <idEventRule>` | <span class="api-method api-put">PUT</span> | `/alert/event/{idEventAlert}/rule/{idEventRule}` |
| `event-alert-rule delete <idEventAlert> <idEventRule>` | <span class="api-method api-delete">DELETE</span> | `/alert/event/{idEventAlert}/rule/{idEventRule}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (32)"
    `agent`, `alert`, `count`, `criticity`, `event`, `eventType`, `groupRecursion`, `idEventAlert`, `idEventRule`, `idGroup`, `idTag`, `idUser`, `logAgent`, `logContent`, `logSource`, `module`, `name`, `operation`, `operatorAgent`, `operatorAlert`, `operatorCriticity`, `operatorEvent`, `operatorEventType`, `operatorIdGroup`, `operatorIdTag`, `operatorIdUser`, `operatorLogAgent`, `operatorLogContent`, `operatorLogSource`, `operatorModule`, `order`, `window`

    `--filter` additionally accepts every other field of the entity (36 in total).

### event-filter { .cli-entity }

Saved event filters

Aliases: `event-filters`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `event-filter list` | <span class="api-method api-post">POST</span> | `/event/filter/list` |
| `event-filter get <idEventFilter>` | <span class="api-method api-get">GET</span> | `/event/filter/{idEventFilter}` |
| `event-filter create` | <span class="api-method api-post">POST</span> | `/event/filter` |
| `event-filter update <idEventFilter>` | <span class="api-method api-put">PUT</span> | `/event/filter/{idEventFilter}` |
| `event-filter delete <idEventFilter>` | <span class="api-method api-delete">DELETE</span> | `/event/filter/{idEventFilter}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (20)"
    `customData`, `idAgent`, `idAgentModule`, `idEventFilter`, `idExtra`, `idGroup`, `idGroupFilter`, `idSourceEvent`, `idUserAck`, `isNotSearch`, `name`, `ownerUser`, `pagination`, `privateFilterUser`, `search`, `searchRecursiveGroups`, `searchSecondaryGroups`, `source`, `textAgent`, `userComment`

    `--filter` additionally accepts every other field of the entity (36 in total).

### event-tag { .cli-entity }

Event tags

Aliases: `event-tags`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `event-tag list` | <span class="api-method api-post">POST</span> | `/event/eventTag/list` |
| `event-tag get <idEventTag>` | <span class="api-method api-get">GET</span> | `/event/eventTag/{idEventTag}` |
| `event-tag create` | <span class="api-method api-post">POST</span> | `/event/eventTag` |
| `event-tag update <idEventTag>` | <span class="api-method api-put">PUT</span> | `/event/eventTag/{idEventTag}` |
| `event-tag delete <idEventTag>` | <span class="api-method api-delete">DELETE</span> | `/event/eventTag/{idEventTag}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (7)"
    `backgroundColor`, `createdAt`, `description`, `idEventTag`, `textColor`, `title`, `updatedAt`

    `--filter` additionally accepts every other field of the entity (12 in total).

*Generated automatically from `pandora-cli docs` (version `0.9.0`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make cli-ref`.*
{: .ref-source }
