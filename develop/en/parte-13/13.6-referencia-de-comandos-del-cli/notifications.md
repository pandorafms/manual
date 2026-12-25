# Notifications and e-mail

Console notifications with their sources and per-user preferences, and the console mail transport.

## Entities

<div class="tabla-entidades" markdown>

| Entity | Summary | Commands |
|---|---|---|
| [`notification`](#notification) | Console notifications, notification sources and per-user preferences | 12 |
| [`email`](#email) | Send e-mail through the console mail transport | 2 |

</div>

### notification { .cli-entity }

Console notifications, notification sources and per-user preferences

Every command is a grouped extra command: the entity has no id of its own. Lists are paginated and accept the filter body with --set or --from-file. message create requires idUser, subject and message; the API answers 400 with the name of the missing field.

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `notification message list` | <span class="api-method api-post">POST</span> | `/notification/message/list` |
| `notification message get <idMessage>` | <span class="api-method api-get">GET</span> | `/notification/message/{idMessage}` |
| `notification message create` | <span class="api-method api-post">POST</span> | `/notification/message` |
| `notification message update <idMessage>` | <span class="api-method api-put">PUT</span> | `/notification/message/{idMessage}` |
| `notification message delete <idMessage>` | <span class="api-method api-delete">DELETE</span> | `/notification/message/{idMessage}` |
| `notification source list` | <span class="api-method api-post">POST</span> | `/notification/source/list` |
| `notification source get <idSource>` | <span class="api-method api-get">GET</span> | `/notification/source/{idSource}` |
| `notification source-user list` | <span class="api-method api-post">POST</span> | `/notification/source_user/list` |
| `notification source-user get <sourceId> <idUser>` | <span class="api-method api-get">GET</span> | `/notification/source_user/{sourceId}/{idUser}` |
| `notification source-user set` | <span class="api-method api-post">POST</span> | `/notification/source_user` |
| `notification source-user update <sourceId> <idUser>` | <span class="api-method api-put">PUT</span> | `/notification/source_user/{sourceId}/{idUser}` |
| `notification source-user delete <sourceId> <idUser>` | <span class="api-method api-delete">DELETE</span> | `/notification/source_user/{sourceId}/{idUser}` |

</div>

**Notes**

- `notification source-user set` — The body fields are sourceId, idUser and preference (global, console, email, both or none).
- `notification source-user update` — The body field is preference (global, console, email, both or none).

### email { .cli-entity }

Send e-mail through the console mail transport

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `email send` | <span class="api-method api-post">POST</span> | `/email/send` |
| `email config` | <span class="api-method api-get">GET</span> | `/mail/config` |

</div>

**Notes**

- `email send` — The body fields are idUser, subject, body and contentType (optional).

*Generated automatically from `pandora-cli docs` (version `0.9.0`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make cli-ref`.*
{: .ref-source }
