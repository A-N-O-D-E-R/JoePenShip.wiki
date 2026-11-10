A Java 25 / Maven / Spring Boot 4 SDK for managing virtual machines across **Proxmox VE**,
**Incus**, and **QEMU** (via QMP) with a provider-neutral core, a standalone CLI, and a Spring
Boot starter, all producible as self-contained executable JARs. A parallel, equally
provider-neutral layer adds domain, DNS and TLS certificate management (ACME DNS-01) on top,
independent of any single virtualization or DNS backend.

```bash
virtualization --provider production vm list --output json
```

## Architecture

![Architecture image](Architecture.png)

The dependency direction is strict and enforced by the module structure itself: `core` never
depends on a provider, Spring, or Picocli. Providers depend only on `core`. The CLI and the
Spring Boot starter are consumers of `core` + the provider modules, they never depend on each
other.

### Module map

| Module | What it is |
|---|---|
| `virtualization-core` | Provider-neutral domain model, `VirtualizationProvider` interface, capability model, async `Operation`, exception hierarchy — plus the parallel image-management model (`ImageProvider`, `Image`, `WorkloadSpec`, ...), see [Image management](Image-Management). Pure Java. |
| `virtualization-vps` | Provider-neutral VPS layer (`Vps`, `VpsSpec`, `VpsManager`) composed above `VirtualizationProvider` + `ImageProvider` — see [VPS management](VPS-Management). Depends only on `virtualization-core`, no provider, no Spring. |
| `virtualization-dns` | Provider-neutral DNS abstraction (`DnsProvider`, `DnsZone`, `DnsRecord`) — no concrete backend (Cloudflare, Route53, ...) is hard-coded here or anywhere else in this SDK. Pure Java. |
| `virtualization-dns-mock` | `InMemoryDnsProvider` — a real, shippable `DnsProvider` for local dev/testing, not a real Cloudflare/Route53 client. |
| `virtualization-domain` | Provider-neutral domain registration + DNS record management (`Domain`, `DomainManager`) composed above `virtualization-dns`. Depends only on `virtualization-core` + `virtualization-dns`. |
| `virtualization-certificate` | Provider-neutral certificate lifecycle (`Certificate`, `CertificateManager`, `AcmeProvider`, `CertificateStore`) — no concrete CA (Let's Encrypt, ZeroSSL, an internal CA) is hard-coded here either. Depends only on `virtualization-core`. |
| `virtualization-acme-mock` | `Dns01AcmeProvider` — a real, tested DNS-01 challenge/validate/cleanup workflow over any `DnsProvider`, but not a real ACME wire client against a real CA. |
| `virtualization-provisioning` | `VpsProvisioningService` — orchestrates `VpsManager` + `DomainManager` + `CertificateManager` for one combined "create a VPS, optionally point DNS at it, optionally get it a TLS certificate" call. A library API, not (yet) wired into the CLI or Spring — see [Domain, DNS & certificate management](Domain-DNS-and-Certificates). |
| `virtualization-deployment` | `CertificateDeployer` — gets a certificate's material onto a deployment target and (optionally) triggers a reverse-proxy reload. `LocalFilesystemCertificateDeployer` is the only implementation, local-filesystem only, not a real SSH-based remote deployer. |
| `virtualization-iam` | Provider-neutral identity and access management (`User`, `Role`, `Group`, `ApiCredential`, `AuthorizationService`) — see [IAM & access control](IAM-and-Access-Control). Pure Java, no framework dependency. |
| `virtualization-iam-store` | `JsonFileIamStore` — the durable file-backed implementation of `virtualization-iam`'s repositories, shared by both the CLI and the Spring auto-configuration (the first repository in this codebase shipped as a real Spring default rather than a CLI-only convenience). |
| `virtualization-project` | Standalone `Project`/`ProjectManager` tenancy model (create/get/list/delete) — see [Projects](Projects). Depends only on `virtualization-core`. Not yet referenced by any other resource type. |
| `virtualization-network` | Provider-neutral network/IPAM/firewall model (`Network`, `Subnet`, `IpamService`, `FirewallRule`) — real IPv4 CIDR address allocation, network-scoped subnet-overlap rejection — see [Network, IPAM & firewall](Network-IPAM-and-Firewall). Depends only on `virtualization-core`. |
| `virtualization-network-store` | `JsonFileNetworkStore` — the durable file-backed implementation of `virtualization-network`'s repositories, and the Spring default (not in-memory): losing allocation state on restart risks handing out an address already live on a running VPS. |
| `virtualization-storage` | Provider-neutral storage-pool/volume/snapshot model and the `StorageProvider` seam interface — see [Storage](Storage). Depends only on `virtualization-core`; no backend dependency. |
| `virtualization-loadbalancer` | Provider-neutral load-balancer/route/backend model and the `LoadBalancerProvider` seam interface — see [Load balancing](Load-Balancing). Depends only on `virtualization-core`; no backend dependency. |
| `virtualization-backup` | Provider-neutral snapshot/backup model (`Snapshot`, `Backup`, `BackupProvider`, `BackupProviderRegistry`) — see [Backup & Snapshots](Backup-and-Snapshots). Depends only on `virtualization-core`; no backend implementation yet. |
| `sablier-core` | Scale-to-zero workload activation core (`WorkloadProvider`, `SessionManager`, readiness checks) — see [Sablier](Sablier). Pure Java, independent of `virtualization-core`. |
| `sablier-incus` | `IncusWorkloadProvider` — Sablier `WorkloadProvider` over `virtualization-incus`, discovering instances via `user.sablier.*` config keys. |
| `virtualization-proxmox` | `VirtualizationProvider` for Proxmox VE, over its HTTPS REST API (API token auth). No `ImageProvider` yet. |
| `virtualization-incus` | `VirtualizationProvider`, `ImageProvider` **and** `StorageProvider` for Incus, over its REST API (mutual TLS). |
| `virtualization-qemu` | `VirtualizationProvider` for a single running QEMU process, over QMP (Unix socket or TCP). No `ImageProvider`. |
| `virtualization-caddy` | `LoadBalancerProvider` for Caddy, over its admin REST API (plain HTTP, default `localhost:2019`). Not a compute backend — implements no `virtualization-core` provider interface. |
| `virtualization-cli` | Standalone Picocli CLI (`virtualization` command), packaged as a self-contained executable JAR. |
| `virtualization-spring-boot-autoconfigure` | `@ConfigurationProperties` + auto-configuration wiring providers (workload and image) from YAML into Spring beans, plus an optional REST API (`.web` package, needs `spring-boot-starter-web`). |
| `virtualization-iam-spring` | Wires `virtualization-iam`/`-iam-store` into a Spring Security filter chain gating `/api/v1/**` by permission — see [IAM & access control](IAM-and-Access-Control). A peer of `virtualization-spring-boot-autoconfigure`, not a dependency of it or vice versa. |
| `virtualization-spring-boot-starter` | Empty starter POM pulling in the autoconfigure module, by Spring Boot convention. |
| `virtualization-spring-security` | Optional OIDC login bridge for your application's own endpoints. Not a dependency of the base starter. |
| `virtualization-example-spring` | Minimal runnable Spring Boot app demonstrating the starter. |

## Documentation

Use the sidebar to navigate. Start with [Getting Started](Getting-Started), then [CLI](CLI) or [Spring Boot Integration](Spring-Boot-Integration).
