# Users and access

Console users with their profile assignments and two-factor settings, ACL profiles, API tokens and console sessions, and the audit trail.

## Entities

<div class="tabla-entidades" markdown>

| Entity | Summary | Commands |
|---|---|---|
| [`user`](#user) | Console users and their profile assignments | 16 |
| [`profile`](#profile) | ACL profiles | 5 |
| [`token`](#token) | API tokens | 8 |
| [`audit-log`](#audit-log) | Console audit log | 2 |

</div>

### user { .cli-entity }

Console users and their profile assignments

Aliases: `users`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `user list` | <span class="api-method api-post">POST</span> | `/user/list` |
| `user get <idUser>` | <span class="api-method api-get">GET</span> | `/user/{idUser}` |
| `user create` | <span class="api-method api-post">POST</span> | `/user` |
| `user update <idUser>` | <span class="api-method api-put">PUT</span> | `/user/{idUser}` |
| `user delete <idUser>` | <span class="api-method api-delete">DELETE</span> | `/user/{idUser}` |
| `user profile list <idUser>` | <span class="api-method api-post">POST</span> | `/user/{idUser}/profiles` |
| `user profile get <idUser> <idUserProfile>` | <span class="api-method api-get">GET</span> | `/user/{idUser}/profiles/{idUserProfile}` |
| `user profile add <idUser> <idProfile>` | <span class="api-method api-post">POST</span> | `/user/{idUser}/profile/{idProfile}` |
| `user profile remove <idUser> <idUserProfile>` | <span class="api-method api-delete">DELETE</span> | `/user/{idUser}/profiles/{idUserProfile}` |
| `user login-info <idUser>` | <span class="api-method api-get">GET</span> | `/user/{idUser}/login` |
| `user notify <idUser>` | <span class="api-method api-post">POST</span> | `/user/{idUser}/notify` |
| `user 2fa status <idUser>` | <span class="api-method api-get">GET</span> | `/user/{idUser}/2fa` |
| `user 2fa disable <idUser>` | <span class="api-method api-post">POST</span> | `/user/{idUser}/2fa/disable` |
| `user 2fa reset <idUser>` | <span class="api-method api-post">POST</span> | `/user/{idUser}/2fa/reset` |
| `user 2fa bulk-disable` | <span class="api-method api-post">POST</span> | `/user/2fa/bulk/disable` |
| `user 2fa disable-all` | <span class="api-method api-post">POST</span> | `/user/2fa/disable/all` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (20)"
    `comments`, `disabled`, `email`, `firstName`, `forceChangePass`, `fullName`, `idSkin`, `idUser`, `isAdmin`, `language`, `lastConnect`, `lastName`, `localUser`, `loginBlocked`, `middleName`, `notLogin`, `phone`, `registered`, `strictAcl`, `timezone`

    `--filter` additionally accepts every other field of the entity (62 in total).

**Notes**

- `user profile list` — A list operation that is NOT named /list. The API requires a filter body, so an empty one is sent when no --set/--from-file is given.
- `user profile add` — The group the profile applies to travels in the body (--set idGroup=N), not in the path.
- `user profile remove` — idUserProfile is the id of the assignment row, the idUserProfile field shown by `user profile list` — not idProfile.
- `user login-info` — An action, not a CRUD verb.
- `user notify` — The body fields are subject, body and contentType (optional); the user comes from the path.
- `user 2fa disable` — The body is optional; reason is stored in the audit log.
- `user 2fa reset` — The new TOTP secret is returned only in this response. The body is optional; reason is stored in the audit log.
- `user 2fa bulk-disable` — The body is a JSON array of user ids, for example ["jdoe","asmith"].
- `user 2fa disable-all` — Affects every user of the console.

### profile { .cli-entity }

ACL profiles

Aliases: `profiles`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `profile list` | <span class="api-method api-post">POST</span> | `/profile/list` |
| `profile get <idProfile>` | <span class="api-method api-get">GET</span> | `/profile/{idProfile}` |
| `profile create` | <span class="api-method api-post">POST</span> | `/profile` |
| `profile update <idProfile>` | <span class="api-method api-put">PUT</span> | `/profile/{idProfile}` |
| `profile delete <idProfile>` | <span class="api-method api-delete">DELETE</span> | `/profile/{idProfile}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (25)"
    `idProfile`, `isAgentDisable`, `isAgentEdit`, `isAgentView`, `isAlertEdit`, `isAlertManagement`, `isDbManagement`, `isEventEdit`, `isEventManagement`, `isEventView`, `isMapEdit`, `isMapManagement`, `isMapView`, `isNetworkConfigEdit`, `isNetworkConfigManagement`, `isNetworkConfigView`, `isPandoraManagement`, `isReportEdit`, `isReportManagement`, `isReportView`, `isUserManagement`, `isVconsoleEdit`, `isVconsoleManagement`, `isVconsoleView`, `name`

    `--filter` additionally accepts every other field of the entity (30 in total).

### token { .cli-entity }

API tokens

Aliases: `tokens`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `token list` | <span class="api-method api-post">POST</span> | `/token/list` |
| `token get <id>` | <span class="api-method api-get">GET</span> | `/token/{id}` |
| `token create` | <span class="api-method api-post">POST</span> | `/token` |
| `token update <id>` | <span class="api-method api-put">PUT</span> | `/token/{id}` |
| `token delete <id>` | <span class="api-method api-delete">DELETE</span> | `/token/{id}` |
| `token session login` | <span class="api-method api-post">POST</span> | `/auth/login` |
| `token session login-mfa` | <span class="api-method api-post">POST</span> | `/auth/login/mfa` |
| `token session logout` | <span class="api-method api-post">POST</span> | `/auth/logout` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (10)"
    `idToken`, `idUser`, `isMobile`, `isPandoraAi`, `label`, `lastUsage`, `sessionExpiresAt`, `sessionId`, `tokenType`, `validity`

    `--filter` additionally accepts every other field of the entity (17 in total).

**Notes**

- `token session login` — Public endpoint. Returns an access token, or status=mfa_required and an mfa_token when the account has two-factor authentication. The refresh token travels in an HttpOnly cookie.
- `token session logout` — Other sessions of the same user stay open.

### audit-log { .cli-entity }

Console audit log

Aliases: `audit`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `audit-log list` | <span class="api-method api-post">POST</span> | `/audit/log/list` |
| `audit-log get <idSession>` | <span class="api-method api-get">GET</span> | `/audit/log/{idSession}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (7)"
    `action`, `aiSession`, `description`, `idSession`, `idUser`, `sourceIp`, `timestamp`

    `--filter` additionally accepts every other field of the entity (15 in total).

*Generated automatically from `pandora-cli docs` (version `0.9.0`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make cli-ref`.*
{: .ref-source }
