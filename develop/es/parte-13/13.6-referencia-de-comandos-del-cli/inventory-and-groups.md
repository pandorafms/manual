# Inventory and groups

Agent groups and tags, and the local and network components used to define modules.

## Entities

<div class="tabla-entidades" markdown>

| Entity | Summary | Commands |
|---|---|---|
| [`group`](#group) | Agent groups | 5 |
| [`tag`](#tag) | Module tags | 5 |
| [`local-component`](#local-component) | Local components (module definitions for software agents) | 5 |
| [`network-component`](#network-component) | Network components (remote module templates) | 5 |
| [`network-component-group`](#network-component-group) | Groups that organise network components | 5 |

</div>

### group { .cli-entity }

Agent groups

Aliases: `groups`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `group list` | <span class="api-method api-post">POST</span> | `/group/list` |
| `group get <idGroup>` | <span class="api-method api-get">GET</span> | `/group/{idGroup}` |
| `group create` | <span class="api-method api-post">POST</span> | `/group` |
| `group update <idGroup>` | <span class="api-method api-put">PUT</span> | `/group/{idGroup}` |
| `group delete <idGroup>` | <span class="api-method api-delete">DELETE</span> | `/group/{idGroup}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (14)"
    `contact`, `customId`, `description`, `enableVisualSetting`, `icon`, `idGroup`, `idSkin`, `isAlertEnabled`, `isPropagate`, `maxAgents`, `name`, `other`, `parent`, `visualSettings`

    `--filter` additionally accepts every other field of the entity (22 in total).

### tag { .cli-entity }

Module tags

Aliases: `tags`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `tag list` | <span class="api-method api-post">POST</span> | `/tag/list` |
| `tag get <idTag>` | <span class="api-method api-get">GET</span> | `/tag/{idTag}` |
| `tag create` | <span class="api-method api-post">POST</span> | `/tag` |
| `tag update <idTag>` | <span class="api-method api-put">PUT</span> | `/tag/{idTag}` |
| `tag delete <idTag>` | <span class="api-method api-delete">DELETE</span> | `/tag/{idTag}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (6)"
    `description`, `idTag`, `mail`, `name`, `phone`, `url`

    `--filter` additionally accepts every other field of the entity (12 in total).

### local-component { .cli-entity }

Local components (module definitions for software agents)

Aliases: `local-components`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `local-component list` | <span class="api-method api-post">POST</span> | `/localComponent/list` |
| `local-component get <idLocalComponent>` | <span class="api-method api-get">GET</span> | `/localComponent/{idLocalComponent}` |
| `local-component create` | <span class="api-method api-post">POST</span> | `/localComponent` |
| `local-component update <idLocalComponent>` | <span class="api-method api-put">PUT</span> | `/localComponent/{idLocalComponent}` |
| `local-component delete <idLocalComponent>` | <span class="api-method api-delete">DELETE</span> | `/localComponent/{idLocalComponent}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (52)"
    `criticalInstructions`, `criticalInverse`, `data`, `description`, `disabledTypesEvent`, `dynamicInterval`, `dynamicMax`, `dynamicMin`, `dynamicNext`, `dynamicTwoTailed`, `eachFf`, `ffTimeout`, `ffType`, `historyData`, `idCategory`, `idDataTranslation`, `idLocalComponent`, `idModuleGroup`, `idModuleType`, `idNetworkComponentGroup`, `idOs`, `isInternal`, `macros`, `max`, `maxCritical`, `maxWarning`, `min`, `minCritical`, `minFfEvent`, `minFfEventCritical`, `minFfEventNormal`, `minFfEventWarning`, `minWarning`, `moduleInterval`, `moduleMacros`, `name`, `osVersion`, `percentageCritical`, `percentageWarning`, `postProcess`, `predictionSampleWindow`, `predictionSamples`, `predictionThreshold`, `strCritical`, `strWarning`, `tags`, `unit`, `unknownInstructions`, `warningInstructions`, `warningInverse`, `warningTime`, `wizardLevel`

    `--filter` additionally accepts every other field of the entity (57 in total).

### network-component { .cli-entity }

Network components (remote module templates)

Aliases: `network-components`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `network-component list` | <span class="api-method api-post">POST</span> | `/networkComponent/list` |
| `network-component get <idNetworkComponent>` | <span class="api-method api-get">GET</span> | `/networkComponent/{idNetworkComponent}` |
| `network-component create` | <span class="api-method api-post">POST</span> | `/networkComponent` |
| `network-component update <idNetworkComponent>` | <span class="api-method api-put">PUT</span> | `/networkComponent/{idNetworkComponent}` |
| `network-component delete <idNetworkComponent>` | <span class="api-method api-delete">DELETE</span> | `/networkComponent/{idNetworkComponent}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (77)"
    `criticalInstructions`, `criticalInverse`, `customInteger1`, `customInteger2`, `customString1`, `customString2`, `customString3`, `description`, `disabledTypesEvent`, `dynamicInterval`, `dynamicMax`, `dynamicMin`, `dynamicNext`, `dynamicTwoTailed`, `eachFf`, `enabled`, `executionType`, `ffType`, `historyData`, `idCategory`, `idDataTranslation`, `idModule`, `idModuleGroup`, `idModuleType`, `idNetworkComponent`, `idNetworkComponentGroup`, `idPlugin`, `isInternal`, `macros`, `manufacturerId`, `max`, `maxCritical`, `maxRetries`, `maxTimeout`, `maxWarning`, `min`, `minCritical`, `minFfEvent`, `minFfEventCritical`, `minFfEventNormal`, `minFfEventWarning`, `minWarning`, `moduleEnabled`, `moduleInterval`, `moduleMacros`, `moduleType`, `name`, `nameOid`, `percentageCritical`, `percentageWarning`, `pluginParameter`, `pluginPass`, `pluginUser`, `postProcess`, `protocol`, `queryClass`, `queryFilters`, `queryKeyField`, `scanFilters`, `scanType`, `snmpCommunity`, `snmpOid`, `strCritical`, `strWarning`, `tags`, `targetIp`, `tcpPort`, `tcpRcv`, `tcpSend`, `unit`, `unknownInstructions`, `value`, `valueOperations`, `warningInstructions`, `warningInverse`, `warningTime`, `wizardLevel`

### network-component-group { .cli-entity }

Groups that organise network components

Aliases: `network-component-groups`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `network-component-group list` | <span class="api-method api-post">POST</span> | `/networkComponentGroup/list` |
| `network-component-group get <idNetworkComponentGroup>` | <span class="api-method api-get">GET</span> | `/networkComponentGroup/{idNetworkComponentGroup}` |
| `network-component-group create` | <span class="api-method api-post">POST</span> | `/networkComponentGroup` |
| `network-component-group update <idNetworkComponentGroup>` | <span class="api-method api-put">PUT</span> | `/networkComponentGroup/{idNetworkComponentGroup}` |
| `network-component-group delete <idNetworkComponentGroup>` | <span class="api-method api-delete">DELETE</span> | `/networkComponentGroup/{idNetworkComponentGroup}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (3)"
    `idNetworkComponentGroup`, `idParentNetworkComponentGroup`, `name`

    `--filter` additionally accepts every other field of the entity (8 in total).

*Generated automatically from `pandora-cli docs` (version `0.9.0`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make cli-ref`.*
{: .ref-source }
