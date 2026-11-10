A permission-gated control-plane layer on top of every module above — off by default everywhere
(CLI, Spring, REST), so enabling it is opt-in and never breaks an existing deployment.

### Core model (`virtualization-iam`, `io.virtualization.sdk.iam`)

| Type | What it is |
|---|---|
| `User` / `Role` / `Group` / `ApiCredential` | Local accounts, named permission bundles, role-granting groups, and machine credentials. `User.passwordHash`/`ApiCredential.tokenHash` are the only sensitive fields — both `toString()` implementations redact them, same pattern as `CertificateMaterial`. |
| `Permission` | A validated `resource:action` pair (e.g. `vps:create`, `domain:records:list`) — a record wrapping two strings, not an enum, so this dependency-free module never has to enumerate every resource type a future one (Projects, Network, ...) might add. `Permissions` is the fixed catalog of valid strings, one per existing CLI command/REST endpoint — a CLI command and its REST equivalent always require the identical permission. |
| `UserManager` / `RoleManager` / `GroupManager` / `ApiCredentialManager` | One manager per aggregate, same shape as `DomainManager`/`CertificateManager` elsewhere in this SDK. |
| `AuthorizationService` | Resolves a `User`'s effective permissions — direct role grants plus roles inherited through group membership. |
| `PasswordHasher` | PBKDF2WithHmacSHA256, 210,000 iterations — the same parameters `virtualization-cli`'s `EncryptedFileCertificateStore` uses, reused here for the same low-entropy-secret threat model. |
| `ApiTokens` | Random 256-bit tokens, verified by a fast SHA-256 digest rather than PBKDF2 — a high-entropy random token needs no artificial slow-hash cost, unlike a human-chosen password. |
| `Bootstrap` | Creates a default `admin` user/role (granted every `Permissions.*` string) *and* an initial API credential for it the first time an IAM store is found completely empty, returning both the one-time password and the one-time API token for the caller to surface exactly once — never persisted in the clear, never returned again. Mints a token, not just a password, because neither the CLI nor the REST layer has any username/password login path wired up; the token is what actually gets the fresh admin in. |

`virtualization-iam-store`'s `JsonFileIamStore` is the durable, file-backed implementation of all
four repositories — one JSON file (`iam.json`) bundling users/roles/groups/API credentials
together, since they cross-reference each other by id and a single file keeps a role deletion's
read-modify-write atomic. Unlike every other `JsonFile*`/`InMemory*` split in this codebase (where
Spring always defaulted to in-memory, "the process stays alive" being good enough), this is the
first repository shipped as the real Spring **default** too — losing every account on a restart is
a genuine defect for IAM, not an acceptable simplification.

### CLI

```
virtualization --api-token <token> vps list --provider production
```

Every existing CLI command gains a `requirePermission(...)` check (a no-op unless
`virtualization.iam.enabled: true` is set in the config file). Enabled, each command needs a
matching permission from `Permissions`, presented via `--api-token` or the
`VIRTUALIZATION_API_TOKEN` environment variable (preferred, for the same shell-history reason
`--passphrase` prefers its own env var). The first enforcement-gated command run against an empty
IAM store bootstraps the default admin and prints its one-time password *and* API token to
**stderr** (never stdout — the token is what you actually pass to `--api-token` next). State lives
in `iam.json`, next to `--config`, shared with any Spring instance pointed at the same file (see
below).

A second command tree, `iam user|role|group|credential`, manages the IAM model itself:

```
virtualization iam user create --username <name> --password <pass>
virtualization iam user list                                                [--output table|json|yaml]
virtualization iam user get            <id>                                 [--output table|json|yaml]
virtualization iam user enable         <id>
virtualization iam user disable        <id>
virtualization iam user set-password   <id> --password <pass>
virtualization iam user assign-role    <id> <role-id>
virtualization iam user remove-role    <id> <role-id>

virtualization iam role create --name <name>
virtualization iam role list                                                [--output table|json|yaml]
virtualization iam role get               <id>                              [--output table|json|yaml]
virtualization iam role delete            <id>
virtualization iam role grant-permission  <id> --permission <resource:action>
virtualization iam role revoke-permission <id> --permission <resource:action>

virtualization iam group create --name <name>
virtualization iam group list                                               [--output table|json|yaml]
virtualization iam group get          <id>                                  [--output table|json|yaml]
virtualization iam group delete       <id>
virtualization iam group add-member    <id> <user-id>
virtualization iam group remove-member <id> <user-id>
virtualization iam group assign-role   <id> <role-id>
virtualization iam group remove-role   <id> <role-id>

virtualization iam credential issue  --owner-id <user-id> --name <label> [--ttl-seconds <n>]
virtualization iam credential list   --owner-id <user-id>                   [--output table|json|yaml]
virtualization iam credential revoke <id>
```

`iam user create`/`list`/`get` never expose `passwordHash`; `iam credential issue` shows the raw
token exactly once, in its response, and never again afterward — the same one-time-reveal contract
`certificate export`'s private key and the bootstrap admin's own credentials already follow.

### REST API

`virtualization-iam-spring` (a peer of `virtualization-spring-boot-autoconfigure`, not a
dependency of it or vice versa — add both to a web application) wires a Spring Security
`SecurityFilterChain` scoped to `/api/v1/**`, activated by `virtualization.iam.enabled=true`:

```yaml
virtualization:
  iam:
    enabled: true
    state-file: /custom/path/iam.json   # optional, default ${user.home}/.virtualization/iam.json
```

Requests authenticate via `Authorization: Bearer <token>`; missing/invalid/expired tokens get
`401`, an authenticated-but-under-permissioned request gets `403`, matching the same distinction
`RestExceptionHandler` already draws elsewhere in this SDK for
`AuthenticationException`/`AuthorizationException`. A `PermissionExpandingAuthenticationFilter`
additionally expands *any* already-authenticated request's `ROLE_x`-shaped authorities (however
they got there — an OIDC login via the optional `virtualization-spring-security` module's own
`ClaimsToRoleMapper`, or anything else) with a matching `Role`'s permissions, without this module
ever depending on how those roles were derived.

`/api/v1/iam/*` manages the model itself — same operations as the `iam` CLI tree above, same
`UserView`/`RoleView`/`GroupView`/`ApiCredentialView` DTOs stripping `passwordHash`/`tokenHash`
before serialization:

| Method & path | |
|---|---|
| `GET /api/v1/iam/users` / `POST /api/v1/iam/users` | list / create, body `{"username","password"}` |
| `GET /api/v1/iam/users/{id}` | get |
| `POST /api/v1/iam/users/{id}/{enable,disable}` | |
| `POST /api/v1/iam/users/{id}/password` | body `{"password"}` |
| `PUT`/`DELETE /api/v1/iam/users/{id}/roles/{roleId}` | assign / remove |
| `GET`/`POST /api/v1/iam/roles` | list / create, body `{"name"}` |
| `GET`/`DELETE /api/v1/iam/roles/{id}` | get / delete |
| `POST /api/v1/iam/roles/{id}/permissions/{grant,revoke}` | body `{"permission"}` |
| `GET`/`POST /api/v1/iam/groups` | list / create, body `{"name"}` |
| `GET`/`DELETE /api/v1/iam/groups/{id}` | get / delete |
| `POST`/`DELETE /api/v1/iam/groups/{id}/members/{userId}` | add / remove |
| `POST`/`DELETE /api/v1/iam/groups/{id}/roles/{roleId}` | assign / remove |
| `POST /api/v1/iam/credentials` | issue, body `{"ownerId","name","ttlSeconds"}`, returns the raw token once |
| `GET /api/v1/iam/credentials?ownerId=<id>` | list |
| `DELETE /api/v1/iam/credentials/{id}` | revoke |
