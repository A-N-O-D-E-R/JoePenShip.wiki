`virtualization-project` is a standalone tenancy model — `Project(id, name, description,
createdAt)` behind `ProjectManager` (create/get/list/delete only). It exists as its own
independent, unreferenced resource: nothing in this SDK scopes a VPS, domain, certificate, or IAM
entity to a `ProjectId` yet. Threading project scoping through the rest of the resource model is
deliberately deferred, separate future work — this increment ships the tenancy primitive on its
own, not the redesign.

Unlike IAM, Projects have no `enabled` flag gating them off by default — `ProjectAutoConfiguration`
always registers an in-memory `ProjectManager` (same "always created, possibly empty" stance as
`ProviderRegistry`), and the CLI always has a `project` command tree. This also means the default
store is **in-memory**, not durable — consistent with the pre-IAM precedent for VPS/domain/
certificate state (losing project metadata on restart is inconvenient, not a lockout, unlike
losing IAM accounts).

CLI:

```
virtualization project list
virtualization project create --name <name> [--description <text>]
virtualization project get <id>
virtualization project delete <id>
```

Each command requires the matching `project:list`/`project:create`/`project:get`/`project:delete`
permission when IAM enforcement is enabled — see [IAM & access control](IAM-and-Access-Control).

REST (`/api/v1/projects`, permission-gated the same way, no separate enabled flag):

| Method & path | |
|---|---|
| `GET`/`POST /api/v1/projects` | list / create, body `{"name","description"}` |
| `GET`/`DELETE /api/v1/projects/{id}` | get / delete |
