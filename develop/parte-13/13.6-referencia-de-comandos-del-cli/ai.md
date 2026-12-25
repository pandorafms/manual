# Pandora AI

The audit of the Pandora AI conversations, its scheduled tasks and the notifications they send.

## Entities

<div class="tabla-entidades" markdown>

| Entity | Summary | Commands |
|---|---|---|
| [`pandora-ai-audit`](#pandora-ai-audit) | Audit of Pandora AI conversations | 4 |
| [`ai-task`](#ai-task) | Pandora AI scheduled tasks | 7 |
| [`ai-notify`](#ai-notify) | Notify the owner of a Pandora AI scheduled task | 1 |

</div>

### pandora-ai-audit { .cli-entity }

Audit of Pandora AI conversations

Read-only. The three lists share one filter body (PandoraAiAuditMessageFilter); its fields are freeSearch, userId, sessionId, role, model, dateFrom and dateTo, sent with --set or --from-file.

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `pandora-ai-audit message list` | <span class="api-method api-post">POST</span> | `/pandora_ai/audit/message/list` |
| `pandora-ai-audit session list` | <span class="api-method api-post">POST</span> | `/pandora_ai/audit/session/list` |
| `pandora-ai-audit session get <userId> <sessionId>` | <span class="api-method api-get">GET</span> | `/pandora_ai/audit/session/{userId}/{sessionId}` |
| `pandora-ai-audit user list` | <span class="api-method api-post">POST</span> | `/pandora_ai/audit/user/list` |

</div>

### ai-task { .cli-entity }

Pandora AI scheduled tasks

create requires firstRun, a Unix timestamp; without it the API answers 400 The first execution is required. periodicity is hourly, daily, weekly, monthly or yearly, and notifySuccess and notifyError are never, on_request or always.

Aliases: `ai-tasks`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `ai-task list` | <span class="api-method api-post">POST</span> | `/pandora_ai/scheduled_task/list` |
| `ai-task get <idScheduledTask>` | <span class="api-method api-get">GET</span> | `/pandora_ai/scheduled_task/{idScheduledTask}` |
| `ai-task create` | <span class="api-method api-post">POST</span> | `/pandora_ai/scheduled_task` |
| `ai-task update <idScheduledTask>` | <span class="api-method api-put">PUT</span> | `/pandora_ai/scheduled_task/{idScheduledTask}` |
| `ai-task delete <idScheduledTask>` | <span class="api-method api-delete">DELETE</span> | `/pandora_ai/scheduled_task/{idScheduledTask}` |
| `ai-task enable <idScheduledTask>` | <span class="api-method api-post">POST</span> | `/pandora_ai/scheduled_task/{idScheduledTask}/enabled` |
| `ai-task run <idScheduledTask>` | <span class="api-method api-post">POST</span> | `/pandora_ai/scheduled_task/{idScheduledTask}/run` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (14)"
    `createdAt`, `enabled`, `firstRun`, `idScheduledTask`, `idUser`, `lastRun`, `lastStatus`, `model`, `name`, `nextRun`, `notifyError`, `notifySuccess`, `periodicity`, `updatedAt`

    `--filter` additionally accepts every other field of the entity (21 in total).

**Notes**

- `ai-task enable` — enabled is required (true or false).

### ai-notify { .cli-entity }

Notify the owner of a Pandora AI scheduled task

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `ai-notify send` | <span class="api-method api-post">POST</span> | `/pandora_ai/notify` |

</div>

**Notes**

- `ai-notify send` — idScheduledTask, event, subject and message are required; the specification publishes no required list, so the API's own 400 is what tells you a field is missing. url is optional.

*Generated automatically from `pandora-cli docs` (version `0.9.0`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make cli-ref`.*
{: .ref-source }
