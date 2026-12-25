# Network Configuration Manager

Network configuration management: the agents under management, their firmware, scripts, templates and vendors.

## Entities

<div class="tabla-entidades" markdown>

| Entity | Summary | Commands |
|---|---|---|
| [`ncm`](#ncm) | Network configuration management (NCM) agents, scripts, templates, firmware and vendors | 51 |

</div>

### ncm { .cli-entity }

Network configuration management (NCM) agents, scripts, templates, firmware and vendors

Every command is a grouped extra command: the entity has no id of its own. Groups are the API path segments in kebab-case. Lists are paginated and accept the filter body with --set or --from-file.

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `ncm agent list` | <span class="api-method api-post">POST</span> | `/ncm/agent/list` |
| `ncm agent get <idAgent>` | <span class="api-method api-get">GET</span> | `/ncm/agent/{idAgent}` |
| `ncm agent enable` | <span class="api-method api-post">POST</span> | `/ncm/agent` |
| `ncm agent bulk` | <span class="api-method api-post">POST</span> | `/ncm/agent/bulk` |
| `ncm agent update <idAgent>` | <span class="api-method api-put">PUT</span> | `/ncm/agent/{idAgent}` |
| `ncm agent delete <idAgent>` | <span class="api-method api-delete">DELETE</span> | `/ncm/agent/{idAgent}` |
| `ncm agent backup list <idAgent>` | <span class="api-method api-post">POST</span> | `/ncm/agent/{idAgent}/backup/list` |
| `ncm agent backup get <idAgent> <idBackup>` | <span class="api-method api-get">GET</span> | `/ncm/agent/{idAgent}/backup/{idBackup}` |
| `ncm agent backup delete <idAgent> <idBackup>` | <span class="api-method api-delete">DELETE</span> | `/ncm/agent/{idAgent}/backup/{idBackup}` |
| `ncm agent backup download <idAgent> <idBackup>` | <span class="api-method api-get">GET</span> | `/ncm/agent/{idAgent}/backup/{idBackup}/download` |
| `ncm agent backup mark <idAgent>` | <span class="api-method api-post">POST</span> | `/ncm/agent/{idAgent}/backup/mark` |
| `ncm agent backup restore <idAgent> <idBackup>` | <span class="api-method api-post">POST</span> | `/ncm/agent/{idAgent}/backup/{idBackup}/restore` |
| `ncm agent queue list <idAgent>` | <span class="api-method api-post">POST</span> | `/ncm/agent/{idAgent}/queue/list` |
| `ncm agent queue delete <idAgent> <idQueue>` | <span class="api-method api-delete">DELETE</span> | `/ncm/agent/{idAgent}/queue/{idQueue}` |
| `ncm agent queue add <idAgent>` | <span class="api-method api-post">POST</span> | `/ncm/agent/{idAgent}/queue` |
| `ncm agent queue clear <idAgent>` | <span class="api-method api-delete">DELETE</span> | `/ncm/agent/{idAgent}/queue` |
| `ncm agent script list <idAgent>` | <span class="api-method api-post">POST</span> | `/ncm/agent/{idAgent}/script/list` |
| `ncm agent script get <idAgent> <idAgentScript>` | <span class="api-method api-get">GET</span> | `/ncm/agent/{idAgent}/script/{idAgentScript}` |
| `ncm agent script create <idAgent>` | <span class="api-method api-post">POST</span> | `/ncm/agent/{idAgent}/script` |
| `ncm agent script update <idAgent> <idAgentScript>` | <span class="api-method api-put">PUT</span> | `/ncm/agent/{idAgent}/script/{idAgentScript}` |
| `ncm agent script delete <idAgent> <idAgentScript>` | <span class="api-method api-delete">DELETE</span> | `/ncm/agent/{idAgent}/script/{idAgentScript}` |
| `ncm firmware list` | <span class="api-method api-post">POST</span> | `/ncm/firmware/list` |
| `ncm firmware get <idFirmware>` | <span class="api-method api-get">GET</span> | `/ncm/firmware/{idFirmware}` |
| `ncm firmware create` | <span class="api-method api-post">POST</span> | `/ncm/firmware` |
| `ncm firmware update <idFirmware>` | <span class="api-method api-put">PUT</span> | `/ncm/firmware/{idFirmware}` |
| `ncm firmware delete <idFirmware>` | <span class="api-method api-delete">DELETE</span> | `/ncm/firmware/{idFirmware}` |
| `ncm script list` | <span class="api-method api-post">POST</span> | `/ncm/script/list` |
| `ncm script get <idScript>` | <span class="api-method api-get">GET</span> | `/ncm/script/{idScript}` |
| `ncm script create` | <span class="api-method api-post">POST</span> | `/ncm/script` |
| `ncm script update <idScript>` | <span class="api-method api-put">PUT</span> | `/ncm/script/{idScript}` |
| `ncm script delete <idScript>` | <span class="api-method api-delete">DELETE</span> | `/ncm/script/{idScript}` |
| `ncm template list` | <span class="api-method api-post">POST</span> | `/ncm/template/list` |
| `ncm template get <idTemplate>` | <span class="api-method api-get">GET</span> | `/ncm/template/{idTemplate}` |
| `ncm template create` | <span class="api-method api-post">POST</span> | `/ncm/template` |
| `ncm template update <idTemplate>` | <span class="api-method api-put">PUT</span> | `/ncm/template/{idTemplate}` |
| `ncm template delete <idTemplate>` | <span class="api-method api-delete">DELETE</span> | `/ncm/template/{idTemplate}` |
| `ncm template script list <idTemplate>` | <span class="api-method api-post">POST</span> | `/ncm/template/{idTemplate}/script/list` |
| `ncm template script get <idTemplate> <idTemplateScript>` | <span class="api-method api-get">GET</span> | `/ncm/template/{idTemplate}/script/{idTemplateScript}` |
| `ncm template script create <idTemplate>` | <span class="api-method api-post">POST</span> | `/ncm/template/{idTemplate}/script` |
| `ncm template script update <idTemplate> <idTemplateScript>` | <span class="api-method api-put">PUT</span> | `/ncm/template/{idTemplate}/script/{idTemplateScript}` |
| `ncm template script delete <idTemplate> <idTemplateScript>` | <span class="api-method api-delete">DELETE</span> | `/ncm/template/{idTemplate}/script/{idTemplateScript}` |
| `ncm vendor list` | <span class="api-method api-post">POST</span> | `/ncm/vendor/list` |
| `ncm vendor get <idVendor>` | <span class="api-method api-get">GET</span> | `/ncm/vendor/{idVendor}` |
| `ncm vendor create` | <span class="api-method api-post">POST</span> | `/ncm/vendor` |
| `ncm vendor update <idVendor>` | <span class="api-method api-put">PUT</span> | `/ncm/vendor/{idVendor}` |
| `ncm vendor delete <idVendor>` | <span class="api-method api-delete">DELETE</span> | `/ncm/vendor/{idVendor}` |
| `ncm vendor model list <idVendor>` | <span class="api-method api-post">POST</span> | `/ncm/vendor/{idVendor}/model/list` |
| `ncm vendor model get <idVendor> <idModel>` | <span class="api-method api-get">GET</span> | `/ncm/vendor/{idVendor}/model/{idModel}` |
| `ncm vendor model create <idVendor>` | <span class="api-method api-post">POST</span> | `/ncm/vendor/{idVendor}/model` |
| `ncm vendor model update <idVendor> <idModel>` | <span class="api-method api-put">PUT</span> | `/ncm/vendor/{idVendor}/model/{idModel}` |
| `ncm vendor model delete <idVendor> <idModel>` | <span class="api-method api-delete">DELETE</span> | `/ncm/vendor/{idVendor}/model/{idModel}` |

</div>

*Generated automatically from `pandora-cli docs` (version `0.9.0`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make cli-ref`.*
{: .ref-source }
