**Adding a new provider module** (e.g. `virtualization-vsphere`):

1. Depend only on `virtualization-core` (never Spring, never another provider).
2. Define a `<Provider>Credentials` type for whatever the backend's auth actually needs — do not
   reuse another provider's credential shape.
3. Implement `VirtualizationProvider`, mapping the backend's own DTOs to `virtualization-core`
   domain records in an `internal` package — never expose a provider DTO through the public API.
4. Drive lifecycle operations through `OperationHandle`, matching whatever async mechanism the
   backend actually offers (task polling like Proxmox, long-poll like Incus, or protocol events
   like QEMU) — don't force one pattern where it doesn't fit.
5. Write tests against an in-process fake server (see `FakeProxmoxServer`/`FakeIncusServer`/
   `FakeQmpServer` for the pattern), never a real backend.
6. Wire it into the CLI's `ProviderFactory` and the Spring `ProviderFactory`/`*ProviderProperties`
   the same way the three existing providers are.

**Exposing more of a provider's REST surface** (LXC containers, snapshots, storage, networks,
Incus profiles/projects): `VirtualizationProvider` deliberately doesn't have methods for these
yet. the spec calls for a *small* public API, and every one of these needs its own capability flag
and CLI/Spring wiring. Add the method to `VirtualizationProvider` (with a matching `Capability`
and default `UnsupportedCapabilityException` for providers that don't implement it), then
implement it per provider.

**Adding a real `DnsProvider`** (Cloudflare, Route53, ...): depend only on `virtualization-dns`
(never `virtualization-domain`/`-certificate`, which depend on it, not the other way round).
Implement `zones()`/`getZone()`/`records()`/`createRecord()`/`updateRecord()`/`deleteRecord()`
against the backend's real API; zone creation stays outside this SDK's `DnsProvider` interface, the
same stance `InMemoryDnsProvider.addZone` already takes. Wire a new `type:` value into
`DnsAutoConfiguration`/`DnsProperties` (Spring) and `DnsConfigLoader` (CLI) alongside the existing
`type: mock`.

**Adding a real `AcmeProvider`** (a real Let's Encrypt/ZeroSSL/internal-CA client): depend only on
`virtualization-certificate` (+ `virtualization-dns` if it's DNS-01-based, like
`virtualization-acme-mock`). `request` stays async (real issuance waits on real challenge
validation); `renew`/`revoke` take the `Certificate` the caller already has, not a bare id. Wire a
new `type:` value into `CertificateAutoConfiguration`/`CertificateProperties` and
`CertificateConfigLoader`.

**Adding a real (SSH-based) `CertificateDeployer`**: depend only on `virtualization-deployment`.
Pull material from the `CertificateStore` you're constructed with (never accept it as a `deploy`
parameter — key material shouldn't have to pass through an unrelated caller). Keep the "known,
fixed set of operations" contract `LocalFilesystemCertificateDeployer` already has — write specific
files, run a specific, restricted reload command — never an arbitrary-command API.

**Adding `ImageProvider` to an existing provider module** (Proxmox, QEMU, or a future one): follow
the same shape `IncusImageProvider` already established — map the backend's own image
representation to `Image` in an `internal` mapper, declare only the `ImageCapability`s actually
implemented, and default the rest of the interface's `pull`/`download`/`importImage` (they already
throw `UnsupportedCapabilityException` unless overridden). Wire it into `ConfigLoader`/
`ProviderFactory` (CLI) and `ProviderFactory` (Spring) via `createImageProvider(name, entry)` —
`Optional.empty()` for provider types that still have none, exactly like Proxmox/QEMU do today.
