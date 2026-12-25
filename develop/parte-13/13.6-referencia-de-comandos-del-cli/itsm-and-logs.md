# ITSM and logs

The Pandora ITSM inventory, and the logs the console retains for the agents.

## Entities

<div class="tabla-entidades" markdown>

| Entity | Summary | Commands |
|---|---|---|
| [`pandora-itsm-inventory`](#pandora-itsm-inventory) | Pandora ITSM inventory | 2 |
| [`log`](#log) | Log entries retained for the agents | 3 |

</div>

### pandora-itsm-inventory { .cli-entity }

Pandora ITSM inventory

Read-only. The list endpoint does not return the declared schema at all — it returns a UI table keyed by id, with display labels for keys and each value wrapped in {data,type} (upstream ticket A13). Columns are therefore left empty so whatever arrives is shown as-is.

Aliases: `pandora-itsm-inventories`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `pandora-itsm-inventory list` | <span class="api-method api-post">POST</span> | `/pandoraITSM/inventory/list` |
| `pandora-itsm-inventory get <idPandoraITSMInventory>` | <span class="api-method api-get">GET</span> | `/pandoraITSM/inventory/{idPandoraITSMInventory}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (9)"
    `agentAddress`, `agentAlias`, `agentDisabled`, `agentUrlAddress`, `groupId`, `groupName`, `idPandoraITSMInventory`, `osName`, `osVersion`

    `--filter` additionally accepts every other field of the entity (13 in total).

### log { .cli-entity }

Log entries retained for the agents

Read-only and cursor paginated. A response carries paginationData.hasMore and paginationData.nextCursor; pass the cursor back as --set cursor=<value> to read the next page (the specification's query parameters also surface as flags, so --cursor <value> is equivalent). The filter body fields are period (all, or hours/days such as 6h or 7d; incompatible with from/to), from, to, sizePage (1 to 1000), cursor and serverId.

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `log agent list` | <span class="api-method api-post">POST</span> | `/log/agent/list` |
| `log agent entry list <idAgent>` | <span class="api-method api-post">POST</span> | `/log/agent/{idAgent}/entry/list` |
| `log agent source list <idAgent>` | <span class="api-method api-post">POST</span> | `/log/agent/{idAgent}/source/list` |

</div>

**Notes**

- `log agent list` — Besides the common fields, the body accepts idAgents (array of agent ids, narrowing only). Next page: pandora-cli log agent list --set period=7d --set cursor=<nextCursor>.
- `log agent entry list` — Besides the common fields, the body accepts source (exact source name; omit it to read all the sources of the agent). Use `log agent source list` to find the source names.

*Generated automatically from `pandora-cli docs` (version `0.9.0`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make cli-ref`.*
{: .ref-source }
