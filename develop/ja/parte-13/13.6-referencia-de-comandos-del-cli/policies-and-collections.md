# Policies and collections

Monitoring policies with their children, queue and links, and the file collections distributed to agents.

## Entities

<div class="tabla-entidades" markdown>

| Entity | Summary | Commands |
|---|---|---|
| [`policy`](#policy) | Policies applied to agents | 80 |
| [`collection`](#collection) | File collections distributed to agents | 16 |

</div>

### policy { .cli-entity }

Policies applied to agents

Aliases: `policies`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `policy list` | <span class="api-method api-post">POST</span> | `/policy/list` |
| `policy get <idPolicy>` | <span class="api-method api-get">GET</span> | `/policy/{idPolicy}` |
| `policy create` | <span class="api-method api-post">POST</span> | `/policy` |
| `policy update <idPolicy>` | <span class="api-method api-put">PUT</span> | `/policy/{idPolicy}` |
| `policy delete <idPolicy>` | <span class="api-method api-delete">DELETE</span> | `/policy/{idPolicy}` |
| `policy copy <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/copy` |
| `policy purge <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/purge` |
| `policy agent list <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/agent/list` |
| `policy agent get <idPolicy> <idPolicyAgent>` | <span class="api-method api-get">GET</span> | `/policy/{idPolicy}/agent/{idPolicyAgent}` |
| `policy agent add <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/agent` |
| `policy agent remove <idPolicy> <idPolicyAgent>` | <span class="api-method api-delete">DELETE</span> | `/policy/{idPolicy}/agent/{idPolicyAgent}` |
| `policy agent restore <idPolicy> <idPolicyAgent>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/agent/{idPolicyAgent}/restore` |
| `policy alert list <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/alert/list` |
| `policy alert get <idPolicy> <idPolicyAlert>` | <span class="api-method api-get">GET</span> | `/policy/{idPolicy}/alert/{idPolicyAlert}` |
| `policy alert create <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/alert` |
| `policy alert update <idPolicy> <idPolicyAlert>` | <span class="api-method api-put">PUT</span> | `/policy/{idPolicy}/alert/{idPolicyAlert}` |
| `policy alert delete <idPolicy> <idPolicyAlert>` | <span class="api-method api-delete">DELETE</span> | `/policy/{idPolicy}/alert/{idPolicyAlert}` |
| `policy alert restore <idPolicy> <idPolicyAlert>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/alert/{idPolicyAlert}/restore` |
| `policy alert-action list <idPolicy> <idPolicyAlert>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/alert/{idPolicyAlert}/action/list` |
| `policy alert-action add <idPolicy> <idPolicyAlert>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/alert/{idPolicyAlert}/action` |
| `policy alert-action remove <idPolicy> <idPolicyAlert> <idPolicyAlertAction>` | <span class="api-method api-delete">DELETE</span> | `/policy/{idPolicy}/alert/{idPolicyAlert}/action/{idPolicyAlertAction}` |
| `policy collection list <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/collection/list` |
| `policy collection available <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/collection/available/list` |
| `policy collection get <idPolicy> <idPolicyCollection>` | <span class="api-method api-get">GET</span> | `/policy/{idPolicy}/collection/{idPolicyCollection}` |
| `policy collection add <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/collection` |
| `policy collection remove <idPolicy> <idPolicyCollection>` | <span class="api-method api-delete">DELETE</span> | `/policy/{idPolicy}/collection/{idPolicyCollection}` |
| `policy collection restore <idPolicy> <idPolicyCollection>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/collection/{idPolicyCollection}/restore` |
| `policy group list <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/group/list` |
| `policy group get <idPolicy> <idPolicyGroup>` | <span class="api-method api-get">GET</span> | `/policy/{idPolicy}/group/{idPolicyGroup}` |
| `policy group add <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/group` |
| `policy group remove <idPolicy> <idPolicyGroup>` | <span class="api-method api-delete">DELETE</span> | `/policy/{idPolicy}/group/{idPolicyGroup}` |
| `policy group restore <idPolicy> <idPolicyGroup>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/group/{idPolicyGroup}/restore` |
| `policy log-module list <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/logModule/list` |
| `policy log-module get <idPolicy> <idPolicyLogModule>` | <span class="api-method api-get">GET</span> | `/policy/{idPolicy}/logModule/{idPolicyLogModule}` |
| `policy log-module create <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/logModule` |
| `policy log-module update <idPolicy> <idPolicyLogModule>` | <span class="api-method api-put">PUT</span> | `/policy/{idPolicy}/logModule/{idPolicyLogModule}` |
| `policy log-module delete <idPolicy> <idPolicyLogModule>` | <span class="api-method api-delete">DELETE</span> | `/policy/{idPolicy}/logModule/{idPolicyLogModule}` |
| `policy log-module enable <idPolicy> <idPolicyLogModule>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/logModule/{idPolicyLogModule}/enable` |
| `policy log-module disable <idPolicy> <idPolicyLogModule>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/logModule/{idPolicyLogModule}/disable` |
| `policy log-module restore <idPolicy> <idPolicyLogModule>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/logModule/{idPolicyLogModule}/restore` |
| `policy module list <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/module/list` |
| `policy module get <idPolicy> <idPolicyModule>` | <span class="api-method api-get">GET</span> | `/policy/{idPolicy}/module/{idPolicyModule}` |
| `policy module create <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/module` |
| `policy module update <idPolicy> <idPolicyModule>` | <span class="api-method api-put">PUT</span> | `/policy/{idPolicy}/module/{idPolicyModule}` |
| `policy module delete <idPolicy> <idPolicyModule>` | <span class="api-method api-delete">DELETE</span> | `/policy/{idPolicy}/module/{idPolicyModule}` |
| `policy module enable <idPolicy> <idPolicyModule>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/module/{idPolicyModule}/enable` |
| `policy module disable <idPolicy> <idPolicyModule>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/module/{idPolicyModule}/disable` |
| `policy module restore <idPolicy> <idPolicyModule>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/module/{idPolicyModule}/restore` |
| `policy plugin list <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/plugin/list` |
| `policy plugin get <idPolicy> <idPolicyPlugin>` | <span class="api-method api-get">GET</span> | `/policy/{idPolicy}/plugin/{idPolicyPlugin}` |
| `policy plugin create <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/plugin` |
| `policy plugin update <idPolicy> <idPolicyPlugin>` | <span class="api-method api-put">PUT</span> | `/policy/{idPolicy}/plugin/{idPolicyPlugin}` |
| `policy plugin delete <idPolicy> <idPolicyPlugin>` | <span class="api-method api-delete">DELETE</span> | `/policy/{idPolicy}/plugin/{idPolicyPlugin}` |
| `policy plugin enable <idPolicy> <idPolicyPlugin>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/plugin/{idPolicyPlugin}/enable` |
| `policy plugin disable <idPolicy> <idPolicyPlugin>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/plugin/{idPolicyPlugin}/disable` |
| `policy plugin restore <idPolicy> <idPolicyPlugin>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/plugin/{idPolicyPlugin}/restore` |
| `policy plugin bulk-delete <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/plugin/bulk/delete` |
| `policy plugin bulk-disable <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/plugin/bulk/disable` |
| `policy plugin bulk-enable <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/plugin/bulk/enable` |
| `policy plugin bulk-restore <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/plugin/bulk/restore` |
| `policy queue list <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/queue/list` |
| `policy queue get <idPolicy> <idPolicyQueue>` | <span class="api-method api-get">GET</span> | `/policy/{idPolicy}/queue/{idPolicyQueue}` |
| `policy queue summary <idPolicy>` | <span class="api-method api-get">GET</span> | `/policy/{idPolicy}/queue/summary` |
| `policy queue add <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/queue` |
| `policy queue apply-pending <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/queue/applyPending` |
| `policy queue clear <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/queue/clear` |
| `policy queue delete <idPolicy> <idPolicyQueue>` | <span class="api-method api-delete">DELETE</span> | `/policy/{idPolicy}/queue/{idPolicyQueue}` |
| `policy external-alert list <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/externalAlert/list` |
| `policy external-alert get <idPolicy> <idPolicyExternalAlert>` | <span class="api-method api-get">GET</span> | `/policy/{idPolicy}/externalAlert/{idPolicyExternalAlert}` |
| `policy external-alert create <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/externalAlert` |
| `policy external-alert delete <idPolicy> <idPolicyExternalAlert>` | <span class="api-method api-delete">DELETE</span> | `/policy/{idPolicy}/externalAlert/{idPolicyExternalAlert}` |
| `policy external-alert restore <idPolicy> <idPolicyExternalAlert>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/externalAlert/{idPolicyExternalAlert}/restore` |
| `policy external-alert-action list <idPolicy> <idPolicyExternalAlert>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/externalAlert/{idPolicyExternalAlert}/action/list` |
| `policy external-alert-action add <idPolicy> <idPolicyExternalAlert>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/externalAlert/{idPolicyExternalAlert}/action` |
| `policy external-alert-action remove <idPolicy> <idPolicyExternalAlert> <idPolicyExternalAlertAction>` | <span class="api-method api-delete">DELETE</span> | `/policy/{idPolicy}/externalAlert/{idPolicyExternalAlert}/action/{idPolicyExternalAlertAction}` |
| `policy fim get <idPolicy>` | <span class="api-method api-get">GET</span> | `/policy/{idPolicy}/fim` |
| `policy fim update <idPolicy>` | <span class="api-method api-put">PUT</span> | `/policy/{idPolicy}/fim` |
| `policy linking list <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/linking/list` |
| `policy linking link <idPolicy> <idAgentModule>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/linking/{idAgentModule}/link` |
| `policy linking bulk-link <idPolicy>` | <span class="api-method api-post">POST</span> | `/policy/{idPolicy}/linking/bulk/link` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (8)"
    `applyToSecondaryGroups`, `createLinkedModules`, `description`, `forceApply`, `idGroup`, `idPolicy`, `name`, `status`

    `--filter` additionally accepts every other field of the entity (13 in total).

**Notes**

- `policy copy` — The specification declares name and idGroup for the new policy.
- `policy purge` — Only queues the operation; run `policy queue list` to follow its progress.
- `policy agent remove` — The relation is only marked pendingDelete, and `policy queue apply-pending` ignores agents in that state. Complete the removal with `policy queue add <idPolicy> --set operation=delete --set idAgent=<idAgent>`.
- `policy alert delete` — The alert is only marked; the deletion takes effect when the policy queue is applied.
- `policy collection remove` — The association is only marked; the removal takes effect when the policy queue is applied.
- `policy group remove` — The relation is only marked; the removal takes effect when the policy queue is applied.
- `policy log-module delete` — The log module is only marked; the deletion takes effect when the policy queue is applied.
- `policy module delete` — The module is only marked; the deletion takes effect when the policy queue is applied.
- `policy plugin delete` — The plugin is only marked; the deletion takes effect when the policy queue is applied.
- `policy plugin bulk-delete` — The body is a JSON array of plugin ids, sent with --from-file (--set cannot build a top-level array); the result reports success and error counts per plugin.
- `policy plugin bulk-disable` — The body is a JSON array of plugin ids, sent with --from-file (--set cannot build a top-level array); the result reports success and error counts per plugin.
- `policy plugin bulk-enable` — The body is a JSON array of plugin ids, sent with --from-file (--set cannot build a top-level array); the result reports success and error counts per plugin.
- `policy plugin bulk-restore` — The body is a JSON array of plugin ids, sent with --from-file (--set cannot build a top-level array); the result reports success and error counts per plugin.
- `policy queue apply-pending` — The specification declares a request body, so an empty one is sent when none is given. It does not process agents marked pendingDelete (`policy agent remove`): to remove an agent from the policy use `policy queue add --set operation=delete --set idAgent=<idAgent>`.
- `policy external-alert create` — The specification requires idAlertTemplate and nameExternModule; exactMatch is optional.
- `policy external-alert delete` — The alert is only marked; the deletion takes effect when the policy queue is applied.
- `policy external-alert-action add` — The specification requires idAlertAction; firesMin, firesMax and moduleActionThreshold are optional.
- `policy fim update` — --set does not parse array literals: --set files='["/a","/b"]' becomes a one-element array holding that text. Repeat the flag for each item (--set files=/a --set files=/b) or send the payload with --from-file.
- `policy linking bulk-link` — The body is a JSON array of objects with idAgentModule (required) and serverId (required on a metaconsole), sent with --from-file (--set cannot build a top-level array).

### collection { .cli-entity }

File collections distributed to agents

Aliases: `collections`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `collection list` | <span class="api-method api-post">POST</span> | `/collection/list` |
| `collection get <idCollection>` | <span class="api-method api-get">GET</span> | `/collection/{idCollection}` |
| `collection create` | <span class="api-method api-post">POST</span> | `/collection` |
| `collection update <idCollection>` | <span class="api-method api-put">PUT</span> | `/collection/{idCollection}` |
| `collection delete <idCollection>` | <span class="api-method api-delete">DELETE</span> | `/collection/{idCollection}` |
| `collection apply <idCollection>` | <span class="api-method api-post">POST</span> | `/collection/{idCollection}/apply` |
| `collection file read <idCollection>` | <span class="api-method api-get">GET</span> | `/collection/{idCollection}/file` |
| `collection file create <idCollection>` | <span class="api-method api-post">POST</span> | `/collection/{idCollection}/file` |
| `collection file update <idCollection>` | <span class="api-method api-put">PUT</span> | `/collection/{idCollection}/file` |
| `collection file delete <idCollection>` | <span class="api-method api-delete">DELETE</span> | `/collection/{idCollection}/file` |
| `collection file download <idCollection>` | <span class="api-method api-get">GET</span> | `/collection/{idCollection}/file/download` |
| `collection file list <idCollection>` | <span class="api-method api-post">POST</span> | `/collection/{idCollection}/file/list` |
| `collection file upload <idCollection>` | <span class="api-method api-post">POST</span> | `/collection/{idCollection}/file/upload` |
| `collection folder create <idCollection>` | <span class="api-method api-post">POST</span> | `/collection/{idCollection}/folder` |
| `collection folder delete <idCollection>` | <span class="api-method api-delete">DELETE</span> | `/collection/{idCollection}/folder` |
| `collection agent list <idCollection>` | <span class="api-method api-post">POST</span> | `/collection/{idCollection}/agent/list` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (6)"
    `description`, `idCollection`, `idGroup`, `name`, `shortName`, `status`

    `--filter` additionally accepts every other field of the entity (11 in total).

`collection file upload` uploads files as multipart/form-data: pass `--file <path>` (or `--file <field>=<path>`, repeatable) and optional text form fields with `--set field=value`. It has no `--from-file`.

`collection file download` returns raw bytes: `--output-file <file>` is required (`--output-file -` writes to stdout), an existing file is replaced only with `--force`, and a failed download leaves no partial file. `--output-file` is the destination; `-o/--output` still selects the output format.

**Notes**

- `collection apply` — The specification declares an empty request body, so an empty one is sent. Run it after changing files so agents pick up the new package.
- `collection file download` — The response is raw bytes, so --output-file <file> is required (use --output-file - to write to stdout). An existing file is only replaced with --force. -o/--output still selects the output format.
- `collection file list` — The folder to browse travels in the body (--set folder=...); omit it to list the root of the collection.
- `collection file upload` — Sends multipart/form-data. Pass the file with --file <path> (or --file <field>=<path>); --set supplies the text form fields folder, decompress, overwrite and permissions. --from-file does not apply. --set coerces numeric-looking values to numbers, so permissions=0755 is sent as the number 755; quote it to keep a string: --set 'permissions="0755"'.
- `collection folder create` — --set coerces numeric-looking values to numbers (permissions=0755 is sent as 755) and true/false to booleans. For a string field quote the value, e.g. --set 'permissions="0755"', or send the payload with --from-file.

*Generated automatically from `pandora-cli docs` (version `0.9.0`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make cli-ref`.*
{: .ref-source }
