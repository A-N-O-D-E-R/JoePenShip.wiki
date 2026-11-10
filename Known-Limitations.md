- `VirtualizationProvider` covers VM/lifecycle listing only. LXC containers (Proxmox), Incus
  containers/images/profiles/networks/storage/projects, and snapshots across all providers are
  reachable via each backend's REST API and already mapped in `virtualization-core`'s domain
  model, but have no interface method yet (see [Extension guide](Extension-Guide)).
- QEMU: `destroy` is unsupported (no such QMP concept); configured VM memory size isn't reported
  (would need `query-memory-size-summary`, not in the initial command set); reconnecting a
  `QmpClient` concurrently with in-flight commands from another thread isn't guaranteed safe.
  It's meant to be driven by one `QemuProvider` at a time.
- Incus client keys must be PKCS#8; legacy PKCS#1 needs converting first (see above). No
  BouncyCastle dependency was added just to parse the older format.
- `virtualization-spring-security` ships no default `SecurityFilterChain` and no default
  `ClaimsToRoleMapper` both are application-specific by nature.
- **Image management**: only `virtualization-incus` implements `ImageProvider`; Proxmox and QEMU
  have none. `ImageProvider.delete` doesn't exist yet (not on the interface, not in the CLI, not
  in the REST API), nor does `SNAPSHOT`/`PUBLISH` (workload → image). Browsing/searching Incus's
  public simplestreams catalogs (`images:`/`ubuntu:`/`ubuntu-daily:`) before a `pull` isn't
  supported — this SDK never speaks simplestreams itself, only the connected Incus server does,
  server-side, during `pull`; you pull by a known alias, you don't discover one through this SDK.
  `download`'s checksum matches only a unified (single-file) Incus image export, not a split
  metadata+rootfs one. The REST API's `pull`/`import`/create-workload endpoints are synchronous
  (bounded 5-minute wait, no polling endpoint) even though the underlying SDK operations are
  async. Incus's `project` scoping (`--project` in the CLI, `providerOptions.project` elsewhere)
  is accepted but not actually threaded through to the Incus API yet — it would need to become a
  query parameter on every request the provider makes, a bigger structural change than what's here
  today. `WorkloadSpec.storage`/`networks`/`mounts`/`ports` are free-form strings, not typed
  structures — nothing has needed more structure than that yet.
- **VPS management**: `VpsManager` is bound to exactly one configured provider
  (`virtualization.vps.provider` in Spring/REST, `--provider` in the CLI), not multi-provider
  routed like the image/workload endpoints — `Vps.provider()` stores the provider *type* (e.g.
  `"incus"`), not a registry key, so there's no way back to a specific registry entry for an
  existing VPS; genuine multi-provider VPS routing needs a bigger structural change than this
  layer has today. `volumeType`/`location`/`project` providerOptions are accepted by
  `DefaultVpsProvisioner` but `IncusProvider` doesn't apply any of them yet (see
  [Incus provisioning](VPS-Management#incus-provisioning)). `TcpReadinessChecker` isn't wired into any default
  `VpsManager` construction (Spring, CLI) — `alwaysReady()` stays the default; opt in explicitly
  if you want a real reachability check before `READY`. The CLI's `JsonFileVpsRepository` does a
  whole-file read-modify-write under an in-process lock only, no OS-level file locking — fine for
  one user driving the CLI sequentially, not for concurrent CLI processes racing the same file.
  `VpsRepository` has exactly two implementations: in-memory (used by the Spring/REST wiring — the
  application process stays alive, so that's sufficient) and the CLI's JSON file; no database-backed
  one exists yet.
- **Domain, DNS & certificate management**: only mock implementations exist —
  `InMemoryDnsProvider` (no real Cloudflare/Route53/...) and `Dns01AcmeProvider` (no real Let's
  Encrypt/ZeroSSL/... wire client); both are genuine, tested implementations of their interfaces,
  not test doubles, they just never talk to a real external service. Nothing anywhere (CLI, REST,
  or otherwise) calls `DomainManager.register` — `domain list`/`domain get` and `GET
  /api/v1/domains` are always empty/`404` unless a caller registers a domain itself, in Java, via
  the `DomainManager` bean/instance (see `VirtualizationWebIntegrationTest.TestApp` for the
  pattern); there is deliberately no `POST /api/v1/domains` or `domain register` CLI command yet.
  `CertificateDeployer` has one implementation, `LocalFilesystemCertificateDeployer` — local
  filesystem only, its reload step only logs, no real SSH-based remote deployer exists.
  `VpsProvisioningService` (VPS + DNS + certificate orchestration) is a library API only — it has
  no CLI command and no Spring bean/REST endpoint of its own yet, a caller wires it up
  programmatically from the three managers it composes. `CertificateRenewalScheduler` doesn't
  schedule itself either — nothing calls it on a timer by default (no `@Scheduled` bean, no CLI cron
  command); a caller decides when `renewDue()` runs. The CLI's certificate material store
  (`certificates.enc`) uses one passphrase for the whole file, derived fresh per read/write (PBKDF2,
  210,000 iterations) — there's no per-certificate key, and rotating the passphrase means
  decrypting with the old one and re-encrypting with the new one yourself, no dedicated command for
  it. `DnsRecordType` covers `A`/`AAAA`/`CNAME`/`TXT`/`MX` only — no `NS`/`SRV`. `ChallengeType`
  names `HTTP_01` but no provider implements it.
- **IAM**: permissions are resource+action scoped only, not yet project-scoped — `Project` now
  exists (see [Projects](Projects)) but no permission, role, or credential references a
  `ProjectId`; every IAM check is still global. `JsonFileIamStore` has the same
  in-process-lock-only, no-OS-file-locking tradeoff every other
  `JsonFile*` repository in this codebase accepts, sharpened slightly here since a long-lived
  Spring process and CLI invocations can now genuinely race on the same file rather than just
  CLI-vs-CLI. `iam user set-password` needs a working, already-permissioned credential to call in
  the first place — if an operator loses *every* admin credential (both the bootstrap password and
  its API token), there's no recovery path short of deleting `iam.json` and re-bootstrapping (which
  discards every other user, role, and group too) or writing a small program directly against
  `UserRepository`/`RoleRepository`. `iam group add-member`/`remove-member` keep both sides of the
  membership relationship in sync (`Group.members` and `User.groups`) — a real bug caught by this
  increment's own end-to-end tests, not a known gap, but worth knowing if a caller ever constructs
  a `Group`/`User` directly instead of through `GroupManager`. The OIDC bridge
  (`PermissionExpandingAuthenticationFilter`) expands *any* already-resolved `ROLE_x` authority
  whose name happens to match a `Role`, from any source — it has no way to distinguish "this role
  came from a trusted OIDC claims mapping" from "this role name coincidentally matches," which is
  fine when the only other authority source is this module's own token filter, but worth knowing
  if a future integration adds a third, less-trusted authority source into the same chain.
- **Projects**: `Project` is a standalone, unreferenced resource — no VPS, domain, certificate,
  DNS record, or IAM entity carries a `ProjectId` yet, so it groups nothing in practice today.
  Threading project scoping through the rest of the resource model is deliberately deferred,
  separate future work. The Spring default store is in-memory (`InMemoryProjectRepository`), so
  project metadata doesn't survive a restart unless a caller supplies their own durable
  `ProjectRepository` bean.
- **Network, IPAM & firewall**: `FirewallRule` is a rule *catalog* only — no provider in this SDK
  enforces it against a real Incus ACL profile or Proxmox firewall API, the same status this SDK
  already accepts for Proxmox LXC containers and Incus networks/storage/snapshots. IPAM allocation
  is IPv4-only; an IPv6 `Subnet` can be created and stored but `IpamService.allocate` throws
  `UnsupportedOperationException` for it — iterating a `/64`-or-larger address space isn't
  practical. `IpamService.allocate` picks the *first* free address by linear scan, not the least-
  recently-used one — fine at homelab/small-network scale, not optimized for a heavily
  churned large subnet. VPS provisioning's subnet wiring lives on `VpsProvisioningService`
  specifically, not the plain `vps create` CLI/REST command — that service itself isn't
  CLI/REST-exposed yet either way, a pre-existing gap this increment didn't change. `Network` is
  not `ProjectId`-scoped, the same gap the IAM bullet above already discloses for every resource in
  this SDK.
- **Storage**: Incus-only — Proxmox and QEMU don't implement `StorageProvider` yet. Storage pools
  are read-only (list/get); pool creation stays an infrastructure-admin operation done directly
  against the backend. Only `custom` volumes are created by this SDK. No live-attach-to-a-running-
  VPS verb — `vps create`'s existing `--storage-pool`/`--volume-type` options cover root-disk
  placement at create time only. `IncusStorageProvider`'s wire-format assumptions (JSON field
  names, sync-vs-async operation semantics for storage-pool/volume/snapshot calls) are based on
  general Incus/LXD REST API knowledge, not verified against a live server — the same "tested
  against a fake, never a real backend" policy every other provider module in this SDK already
  accepts.
- **Load balancing**: Caddy-only — Traefik/HAProxy/Envoy aren't implemented. The provider assumes
  it is the **sole owner** of the target Caddy instance's config: every mutation reads the whole
  document, edits it in memory, and `POST /load`s it back, so a Caddy instance with config from
  another source (hand-edited, another tool) will have that config silently overwritten on the
  next call — not a general-purpose Caddy config editor. Standalone, like Storage — nothing in
  `VpsProvisioningService`/`VpsProvisioningProfile` references load balancing; a VPS is added to a
  backend pool as an explicit separate step. `CaddyLoadBalancerProvider`'s wire-format assumptions
  (the exact JSON shape under `apps.http.servers`) are based on Caddy's documented JSON config
  structure, not verified against a live instance — same disclosed-assumption policy as Storage's
  Incus client. Health-check durations are formatted as whole seconds only, not a general
  duration-string parser. `Backend` dial-address parsing (`host:port`, split on the last `:`)
  doesn't handle raw IPv6 literals correctly — a homelab/hostname-focused scope, not a general URI
  parser.
