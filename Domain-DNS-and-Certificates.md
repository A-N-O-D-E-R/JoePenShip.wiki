A second, parallel higher-level layer, independent of both the VPS layer and any single
virtualization/DNS/CA backend:

```
                                  VpsProvisioningService
                                  (virtualization-provisioning)
                                          │
                    ┌─────────────────────┼─────────────────────┐
                    ▼                     ▼                     ▼
               VpsManager            DomainManager         CertificateManager
                                          │                     │
                                    DnsProviderRegistry    AcmeProviderRegistry
                                          │                     │
                                     DnsProvider            AcmeProvider
                              (InMemoryDnsProvider,      (Dns01AcmeProvider,
                               real backend later)         real CA later)
```

`virtualization-domain` and `virtualization-certificate` never depend on Incus, Proxmox, QEMU, or
each other's concrete backend — a domain is never tied to "the Incus provider that happens to host
it", and neither Cloudflare nor Let's Encrypt is hard-coded anywhere in this SDK. Every concrete
provider shipped so far is a **mock**: a real, tested, shippable implementation of its interface
(`InMemoryDnsProvider` genuinely stores zones/records; `Dns01AcmeProvider` genuinely runs the
RFC 8555 §8.4 DNS-01 challenge/validate/cleanup workflow against whatever `DnsProvider` it's given)
but never talks to a real external service — no real Cloudflare, no real Let's Encrypt. Adding one
is a new provider module, following the same shape described in [Extension guide](Extension-Guide).

### Core model

| Type | What it is |
|---|---|
| `DnsProvider` (`virtualization-dns`) | `zones()`/`getZone()`/`records()`/`createRecord()`/`updateRecord()`/`deleteRecord()` — a DNS backend. `DnsZone.name()` (e.g. `example.com`) and `DnsRecord.name()`/`DnsRecordSpec.name()` (zone-relative, e.g. `app`) are the two identities everything else is built on. |
| `DnsProviderRegistry` | Named map of `DnsProvider`s (`virtualization.dns.providers.*`), mirrors `ProviderRegistry`. |
| `InMemoryDnsProvider` (`virtualization-dns-mock`) | Zones registered via `addZone` (not part of the `DnsProvider` interface — real backends manage zone creation outside this SDK); records genuinely stored, `synchronized`, single lock per instance. |
| `Domain` / `DomainId` / `DomainManager` / `DefaultDomainManager` (`virtualization-domain`) | `register(name)` normalizes (lower-case, trailing-dot-stripped, punycode via `IDN.toASCII`) and stores a `Domain` with no DNS provider yet; `associateDnsProvider` names one `DnsProviderRegistry` entry. Record management (`createRecord`/`updateRecord`/`deleteRecord`/`listRecords`) resolves a domain to its owning zone by walking up the label chain (`app.example.com` → `example.com`) since `DnsProvider.getZone` is exact-match only — a registered domain is usually a subdomain of the zone that actually owns it. |
| `Certificate` / `CertificateId` / `CertificateStatus` (`virtualization-certificate`) | Metadata only (`REQUESTED, PENDING, ACTIVE, EXPIRING, EXPIRED, REVOKED, FAILED`) — never a private key, cert body, or chain. |
| `CertificateMaterial` / `CertificateStore` | The sensitive counterpart — PEM certificate, private key, chain — held behind a separate store, never returned by `CertificateManager` or any REST/CLI list/get response. `toString()` is fully redacted. `CertificateManager` itself never touches `CertificateStore`; only an `AcmeProvider` implementation that actually produces key material does. |
| `CertificateRequest` / `ChallengeType` | What a caller supplies to request a certificate — domains, issuer (an `AcmeProviderRegistry` key), challenge type (`DNS_01` implemented, `HTTP_01` named but not yet supported by any provider). |
| `AcmeProvider` / `AcmeProviderRegistry` | A CA (or CA-like) backend: async `request`, synchronous `get`/`renew`/`revoke`. `renew`/`revoke` take the `Certificate` the caller already has, not a bare id — an out-of-process caller (any CLI invocation, any future non-singleton deployment) can't otherwise tell a provider what a bare opaque id even refers to. |
| `Dns01AcmeProvider` (`virtualization-acme-mock`) | DNS-01 over a composed `DnsProvider`: creates `_acme-challenge.<domain>` TXT records (RFC 8555 §8.4 — always this name, apex included, never `@`) per requested domain, "validates" (no real external CA to wait on), issues, and always cleans the TXT records up afterward, success or failure. |
| `CertificateManager` / `DefaultCertificateManager` | `requestCertificate` (synchronous facade over `AcmeProvider#request`, awaits internally), `renew`/`revoke` (blocked with `IllegalStateException` on an already-`REVOKED`/`FAILED` certificate — needs explicit recovery, not a blind retry), `get`/`list`. |
| `CertificateRenewalScheduler` | On-demand batch: renews every certificate expiring within a window (default 30 days) via `CertificateManager`. Does not schedule itself — a Spring `@Scheduled` method or a cron job decides when to call `renewDue()`. One certificate's failure never blocks another's renewal in the same run. |
| `VpsProvisioningService` / `VpsProvisioningProfile` (`virtualization-provisioning`) | Orchestrates all three managers for one `provision(VpsSpec, profile)` call: `BASIC` (VPS only), `DOMAIN` (+ DNS records for `VpsSpec.domains()`, governed by `VpsSpec.dnsPolicy()` — `NONE`/`CREATE`/`CREATE_AND_UPDATE`), `HTTPS`/`WEB_SERVER` (+ a certificate request if `VpsSpec.tlsEnabled()`). DNS integration only works for a VPS with a caller-specified static IP — nothing in this SDK retrieves a provider-assigned/DHCP runtime IP yet, so a domain with no static IP simply has its DNS step skipped (logged, not failed). Not wired into the CLI or Spring yet — a library API, called programmatically. |
| `CertificateDeployer` / `LocalFilesystemCertificateDeployer` (`virtualization-deployment`) | Gets a certificate's material onto a `DeploymentTarget` (`VpsDeploymentTarget` today: a directory + a `ReverseProxy` to reload) and triggers a reload. Pulls material from its own `CertificateStore` — no `CertificateMaterial` parameter, so key material never has to pass through a caller that only wants to trigger a deployment. `LocalFilesystemCertificateDeployer` writes `cert.pem`/`privkey.pem`/`chain.pem` atomically (temp-write, then `ATOMIC_MOVE`; any existing file is kept as `.previous`, never deleted, so a failure before the move leaves the previously-deployed files untouched) and only *logs* a reload — not a real SSH-based remote deployer yet. |

### CLI

See [Commands](CLI#commands) above for the full command reference and the CLI's own state/passphrase
persistence notes.

### REST API

Exposed by `virtualization-spring-boot-autoconfigure` when `spring-boot-starter-web` is present and
gated independently per subsystem (see [Spring Boot integration](Spring-Boot-Integration)):

| Method & path | Gate | |
|---|---|---|
| `GET /api/v1/domains` | `virtualization.domains.enabled=true` | list |
| `GET /api/v1/domains/{name}` | | get |
| `GET /api/v1/domains/{name}/records` | | list DNS records |
| `POST /api/v1/domains/{name}/records` | | create a DNS record, body `{"name","type","value","ttl","priority"}` |
| `DELETE /api/v1/domains/{name}/records/{id}` | | delete |
| `GET /api/v1/certificates` | `virtualization.certificates.enabled=true` | list |
| `GET /api/v1/certificates/{id}` | | get |
| `POST /api/v1/certificates` | | request, body `{"domains","issuer","challenge"}`, returns metadata only, never key material |
| `POST /api/v1/certificates/{id}/renew` | | renew — `409` if the certificate is `REVOKED`/`FAILED` |
| `POST /api/v1/certificates/{id}/revoke` | | revoke |

There's no `POST /api/v1/domains` (domain registration) — see
[Known limitations](Known-Limitations).
