# Servers and system

Pandora FMS servers and their status, system values and counters, bulk operations, data translations, and the vulnerabilities and patches reported by agents.

## Entities

<div class="tabla-entidades" markdown>

| Entity | Summary | Commands |
|---|---|---|
| [`server`](#server) | Pandora FMS servers and their status | 3 |
| [`system`](#system) | Console system information | 2 |
| [`data-translation`](#data-translation) | Data translation definitions | 5 |
| [`bulk-draft`](#bulk-draft) | Bulk operation drafts | 4 |
| [`bulk-queue`](#bulk-queue) | Bulk operation queue | 3 |
| [`security-vulnerability`](#security-vulnerability) | Security vulnerabilities reported by agents | 2 |
| [`windows-patch`](#windows-patch) | Windows patches reported by agents | 2 |

</div>

### server { .cli-entity }

Pandora FMS servers and their status

Aliases: `servers`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `server list` | <span class="api-method api-post">POST</span> | `/server/list` |
| `server get <idServer>` | <span class="api-method api-get">GET</span> | `/server/{idServer}` |
| `server summary` | <span class="api-method api-get">GET</span> | `/server/summary` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (23)"
    `description`, `disabled`, `execProxy`, `idGroup`, `idServer`, `ipAddress`, `keepalive`, `lagModules`, `lagTime`, `laststart`, `master`, `myModules`, `name`, `port`, `queuedModules`, `serverKeepalive`, `serverKeepaliveUtimestamp`, `serverType`, `statUtimestamp`, `status`, `threads`, `totalModulesRunning`, `version`

    `--filter` additionally accepts every other field of the entity (39 in total).

**Notes**

- `server summary` — Counts only the servers in the groups the user can manage; a user without any gets a total of 0.

### system { .cli-entity }

Console system information

Every command is a grouped extra command. Read-only values the console exposes about itself.

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `system timezone` | <span class="api-method api-get">GET</span> | `/system/timezone` |
| `system self-monitoring-agent-name` | <span class="api-method api-get">GET</span> | `/system/selfMonitoringAgentName` |

</div>

### data-translation { .cli-entity }

Data translation definitions

Aliases: `data-translations`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `data-translation list` | <span class="api-method api-post">POST</span> | `/dataTranslation/list` |
| `data-translation get <idDataTranslation>` | <span class="api-method api-get">GET</span> | `/dataTranslation/{idDataTranslation}` |
| `data-translation create` | <span class="api-method api-post">POST</span> | `/dataTranslation` |
| `data-translation update <idDataTranslation>` | <span class="api-method api-put">PUT</span> | `/dataTranslation/{idDataTranslation}` |
| `data-translation delete <idDataTranslation>` | <span class="api-method api-delete">DELETE</span> | `/dataTranslation/{idDataTranslation}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (3)"
    `idDataTranslation`, `name`, `values`

    `--filter` additionally accepts every other field of the entity (9 in total).

### bulk-draft { .cli-entity }

Bulk operation drafts

Aliases: `bulk-drafts`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `bulk-draft list` | <span class="api-method api-post">POST</span> | `/bulkDraft/list` |
| `bulk-draft get <idBulkDraft>` | <span class="api-method api-get">GET</span> | `/bulkDraft/{idBulkDraft}` |
| `bulk-draft delete <idBulkDraft>` | <span class="api-method api-delete">DELETE</span> | `/bulkDraft/{idBulkDraft}` |
| `bulk-draft delete-mine` | <span class="api-method api-delete">DELETE</span> | `/bulkDraft/user` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (7)"
    `createdAt`, `data`, `idBulkDraft`, `operationType`, `target`, `updatedAt`, `userId`

    `--filter` additionally accepts every other field of the entity (10 in total).

**Notes**

- `bulk-draft delete-mine` — A collection-level delete with no {id}, outside the convention.

### bulk-queue { .cli-entity }

Bulk operation queue

Partial CRUD; queue entries are created by the console, not the API.

Aliases: `bulk-queues`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `bulk-queue list` | <span class="api-method api-post">POST</span> | `/bulkQueue/list` |
| `bulk-queue get <idBulkQueue>` | <span class="api-method api-get">GET</span> | `/bulkQueue/{idBulkQueue}` |
| `bulk-queue delete <idBulkQueue>` | <span class="api-method api-delete">DELETE</span> | `/bulkQueue/{idBulkQueue}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (9)"
    `createdAt`, `data`, `errorMessage`, `idBulkQueue`, `operationType`, `status`, `target`, `updatedAt`, `userId`

    `--filter` additionally accepts every other field of the entity (12 in total).

### security-vulnerability { .cli-entity }

Security vulnerabilities reported by agents

Aliases: `security-vulnerabilities`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `security-vulnerability list` | <span class="api-method api-post">POST</span> | `/securityVulnerability/list` |
| `security-vulnerability get <idAgent> <hash> <utimestamp>` | <span class="api-method api-get">GET</span> | `/securityVulnerability/{idAgent}/{hash}/{utimestamp}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (5)"
    `data`, `dataType`, `hash`, `idAgente`, `utimestamp`

    `--filter` additionally accepts every other field of the entity (11 in total).

**Notes**

- `security-vulnerability get` — A vulnerability has a composite key: the agent id, the hash and the timestamp shown by `security-vulnerability list`.

### windows-patch { .cli-entity }

Windows patches reported by agents

Aliases: `windows-patches`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `windows-patch list` | <span class="api-method api-post">POST</span> | `/windowsPatch/list` |
| `windows-patch get <idAgent> <kb> <utimestamp>` | <span class="api-method api-get">GET</span> | `/windowsPatch/{idAgent}/{kb}/{utimestamp}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (4)"
    `description`, `idAgente`, `kb`, `utimestamp`

    `--filter` additionally accepts every other field of the entity (10 in total).

**Notes**

- `windows-patch get` — A patch has a composite key: the agent id, the KB identifier and the timestamp shown by `windows-patch list`.

*Generated automatically from `pandora-cli docs` (version `0.9.0`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make cli-ref`.*
{: .ref-source }
