```
./mvnw clean verify
```

runs the full suite — 740+ tests, no external services:

- **Core**: domain model validation, provider registry, capability enforcement, `Operation`
  lifecycle (progress bounds, completion, failure, timeout), plus the image-management model
  (`Image`/`ImageReference`/`ImageQuery`/`ImageCapabilities`, `ImagePullOperation`/
  `ImageImportOperation`/`CreateWorkloadOperation` composing the same `Operation` machinery,
  `ImageSource`, `ImageDownload`, `WorkloadSpec`, default-`UnsupportedCapabilityException`
  behavior for both `ImageProvider` and `VirtualizationProvider.createFromImage`).
- **Proxmox / Incus**: HTTP transport, JSON envelope parsing, HTTP-status → exception mapping,
  VM lifecycle (success and failure), against an in-process fake server built on the JDK's own
  `com.sun.net.httpserver.HttpServer` (no test-only HTTP dependency). Incus additionally covers
  image list/inspect/aliases/search, streamed pull/download/import (including upload byte-count
  progress and download-side no-full-buffering), `createFromImage` under all three
  `ImageAvailabilityPolicy` values, and VPS-provisioning-related cloud-init synthesis (including a
  YAML-injection defense test) and `devices` overrides (root disk, nic).
- **VPS**: `DefaultVpsManager`'s full state machine (every legal/illegal transition, idempotency,
  concurrent `create()` under a `CountDownLatch`-synchronized fixed thread pool sized to the party
  count, readiness-check retry/failure), `DefaultVpsProvisioner` composing fakes of both
  `VirtualizationProvider` and `ImageProvider`, and `TcpReadinessChecker` against a real loopback
  `ServerSocket`.
- **QEMU**: greeting/handshake, request-id correlation, error responses, command timeout,
  asynchronous events, reconnect — against a fake QMP server over TCP, plus a raw AF_UNIX socket
  smoke test for the Unix transport.
- **DNS / Domain**: `InMemoryDnsProvider`'s zone/record CRUD; `DefaultDomainManager`'s
  register/normalize/associate-provider flow and label-walking zone resolution (exact-match apex
  and subdomain cases both).
- **Certificate / ACME**: `DefaultCertificateManager`'s full status lifecycle including the
  renew/revoke-blocked-on-`REVOKED`/`FAILED` guard; `Dns01AcmeProvider`'s real DNS-01 workflow
  (challenge record creation, cleanup always running via `try`/`finally` even on failure, a repeated
  full-reactor run that specifically guards against a once-real race between `succeed()` and
  cleanup completing); `CertificateRenewalScheduler`'s due/not-due/blocked-status/partial-failure
  behavior.
- **Provisioning / Deployment**: `VpsProvisioningService` across all four profiles (including the
  no-static-IP-skips-DNS case and the `CREATE`-vs-`CREATE_AND_UPDATE` policy difference);
  `LocalFilesystemCertificateDeployer`'s atomic file rotation (a failure mid-write leaves the
  previously-deployed files untouched, verified by forcing a failure between steps).
- **CLI**: full command-tree execution via Picocli's `CommandLine` against a fake provider —
  output formatting per `--output`, exit codes, `--provider`/`--output` position independence,
  config file parsing and validation, plus `image`/`workload` command coverage (list, search,
  get, pull, download to a temp file, import, workload create), `vps` command coverage
  (create/list/get/lifecycle/rebuild), and `domain`/`dns`/`certificate` command coverage (DNS
  records and certificates surviving *separate* `execute()` calls — the CLI-persistence property
  that matters, not just in-JVM object reuse; `certificate renew`/`revoke` specifically proven to
  succeed on a certificate requested in an *earlier* invocation, the regression the
  `AcmeProvider.renew`/`.revoke` id-to-`Certificate` signature change fixed; the private-key export
  gate refusing without both `--include-private-key` and `--yes`).
- **Spring**: `ApplicationContextRunner`-based auto-configuration tests — property binding,
  multi-provider wiring for both `ProviderRegistry` and `ImageProviderRegistry`,
  `@ConditionalOnMissingBean` overrides, understandable startup failure on missing configuration,
  `VpsController`'s `@ConditionalOnBean`/`@ConditionalOnProperty` gating (and the equivalent for
  `DomainController`/`CertificateController` — each independently off unless its own
  `virtualization.{domains,certificates}.enabled` flag is set), plus a full `@SpringBootTest`
  context-load test in the example app (now exercising the VM, image, and VPS
  `CommandLineRunner`s at real startup, the last one gracefully reporting "not configured" since
  `VpsService` injects `Optional<VpsManager>`). The REST layer is tested twice: controller unit
  tests via `MockHttpServletRequest`/`Response`, and a `@SpringBootTest` firing real HTTP requests
  at a live embedded Tomcat (including `/api/v1/vps` create/get/409-on-invalid-transition and
  `/api/v1/domains`/`/api/v1/certificates` end to end) — the latter is what caught a routing bug (a
  multi-segment `{id}` needs Spring's `{*id}` capture syntax, not `{id:.+}`) and a binding bug
  (`-parameters` javac flag) that the unit tests alone did not.
- **IAM**: `PasswordHasher`/`ApiTokens` round-trip and rejection behavior; `DefaultAuthorizationService`
  direct-grant/group-inherited-grant/revoked-role/disabled-user cases; `DefaultGroupManager`
  keeping `Group.members`/`User.groups` in sync in both directions; `Bootstrap`'s empty-store-only
  admin+role+API-credential creation; `JsonFileIamStore`'s cross-instance persistence for all four
  aggregates in one shared file; a real embedded-Tomcat `SecurityFilterChain` integration test
  (`401` with no token, `403` under-permissioned, security-cleared-through-to-a-real-`404`
  correctly-permissioned, and the `anyRequest().authenticated()` catch-all for a path outside the
  fixed permission catalog); a second embedded-Tomcat suite exercising the full `/api/v1/iam/*`
  management loop end to end (create a role, grant it a permission, create a user, assign the role,
  issue that user a credential, confirm the *freshly issued* token authenticates with exactly the
  granted permission and stops working the moment the user is disabled — and the same for a
  permission granted only through group membership); CLI coverage proving enforcement stays off by
  default, an empty store bootstraps and prints its one-time password *and* API token to stderr,
  the `iam user/role/group/credential` command tree mirrors that same end-to-end loop across
  separate `execute()` calls, and a token minted directly against the CLI's own `iam.json`
  authenticates successfully in a *separate* `execute()` call.
- **Projects**: `DefaultProjectManager` create/get/list/delete plus duplicate-name rejection;
  `ProjectController` unit tests; CLI `project` command coverage across *separate* `execute()`
  calls, proving `JsonFileProjectRepository` bridges CLI invocations the same way VPS/domain state
  does.
- **Network, IPAM & firewall**: `CidrBlock` IPv4 math (valid/invalid CIDR parsing, contains/
  overlaps, usable-host enumeration excluding network/broadcast/gateway, `/31` RFC-3021 and `/32`
  single-address edge cases, IPv6 operations throwing `UnsupportedOperationException`);
  `DefaultSubnetManager` overlap rejection (same network vs. different network); `DefaultIpamService`
  (allocate/release/re-allocate-after-release/exhausted-subnet/double-release-is-a-no-op/IPv6-throws);
  `DefaultFirewallRuleManager` port-range validation; `JsonFileNetworkStore` cross-instance
  persistence for all four aggregates; `VpsSpec.Builder.from` round-trip equality across every
  field; `VpsProvisioningService`'s subnet-aware `provision` overload (allocated IP flows into the
  created `Vps`, release-on-VPS-creation-failure, no-release-on-downstream-DNS/certificate-failure,
  conflicting-static-IP rejection, no-IpamService-configured rejection) proven without disturbing
  any of the module's existing (unmodified, still-passing) provisioning tests; CLI `network`/
  `subnet`/`ip`/`firewall-rule` command coverage across *separate* `execute()` calls; Spring
  controller unit tests for all four REST resources.
- **Storage**: `IncusStorageProviderTest` against an extended `FakeIncusServer` (new in-memory
  pool/volume/snapshot state and routes) — pools list/get (incl. unknown-pool →
  `ResourceNotFoundException`), volume create/get/list/delete, resize (proves the
  get-then-merge-then-put path preserves other config keys), snapshot create/list/restore/delete;
  light record-validation tests in `virtualization-storage` itself; CLI `storage-pool`/`volume`/
  `volume snapshot` command coverage and Spring controller unit tests, both against a hand-written
  in-memory `FakeStorageProvider` (not `FakeIncusServer` — CLI/Spring tests never talk HTTP).
- **Load balancing**: `CaddyLoadBalancerProviderTest` against a new `FakeCaddyServer` (in-memory
  `GET /config/` / `POST /load`) — create/get/list/delete load balancer, create/get/list/update/
  delete route, duplicate-name rejection, unknown-load-balancer/unknown-route →
  `ResourceNotFoundException`, a round-trip proof that `updateRoute` fully replaces the backend
  list rather than merging it; light record-validation tests in `virtualization-loadbalancer`
  itself; CLI `load-balancer`/`route` command coverage and Spring controller unit tests, both
  against a hand-written in-memory `FakeLoadBalancerProvider`.

Real-backend integration tests are out of scope for this SDK's default build, by design (section
19 of the original spec) — every provider module's tests exercise the real wire protocol, just
against a fake implementation of the other end.
