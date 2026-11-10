Every provider entry lives under `virtualization.providers.<name>` (CLI YAML file or Spring
`application.yml`, identical shape either way) and always has a `type` discriminator.

### Proxmox

```yaml
virtualization:
  providers:
    production:
      type: proxmox
      endpoint: https://pve.example.com:8006   # required
      token-id: root@pam!sdk                    # required — user@realm!tokenName
      token-secret: ${PROXMOX_TOKEN_SECRET}      # required, never logged
      verify-ssl: true                           # optional, default true
```

Authenticates with a Proxmox **API token** (`Authorization: PVEAPIToken=...`) over HTTPS via
`java.net.http.HttpClient`, no `pvesh`/`qm`/`pct` shell-outs. Supports QEMU VM listing and
lifecycle (start/stop/reboot/shutdown/destroy); operations are driven to completion by polling
the Proxmox task API. LXC containers, snapshots, storage and networks are reachable through the
Proxmox REST API and mapped by `virtualization-core`'s domain model, but `VirtualizationProvider`
itself has no methods for them yet — see [Extension guide](Extension-Guide).

### Incus

```yaml
virtualization:
  providers:
    containers:
      type: incus
      endpoint: https://incus.example.com:8443     # required
      client-cert-path: /path/to/client-cert.pem     # required — PEM X.509 certificate
      client-key-path: /path/to/client-key.pem       # required — PEM PKCS#8 private key
      verify-ssl: true                                # optional, default true
```

Authenticates with **mutual TLS** : Incus has no bearer-token header; the trusted client
certificate presented during the TLS handshake *is* the credential. The private key must be
PKCS#8 (`-----BEGIN PRIVATE KEY-----`); convert a legacy PKCS#1 key with:

```bash
openssl pkcs8 -topk8 -nocrypt -in key.pem -out key8.pem
```

Only Incus instances of type `virtual-machine` are exposed through `listVirtualMachines()` today
— see [Extension guide](Extension-Guide) for containers/profiles/networks/storage. Images are
covered separately: Incus is the only provider with an `ImageProvider` so far — see
[Image management](Image-Management).

### QEMU / QMP

```yaml
virtualization:
  providers:
    local:
      type: qemu
      socket: /run/qemu/myvm.qmp   # a Unix domain socket, OR:
      # host: 127.0.0.1            # a TCP endpoint (mutually exclusive with `socket`)
      # port: 4444
```

Talks **QMP** directly (QEMU's own JSON control protocol) — never shells out to
`qemu-system-x86_64`. A QMP socket controls exactly one already-running QEMU process (there is no
cluster or VM-catalog concept), so one `qemu` provider entry manages exactly one VM, identified
by the entry's own name (`local` above). Supported QMP commands: `query-status`, `cont`, `stop`,
`system_reset`, `system_powerdown`, `query-cpus`. `destroy` is intentionally **unsupported**
(`UnsupportedCapabilityException`). QMP has no VM-teardown concept; tearing down the process is
outside what the protocol itself exposes.

Lifecycle operations complete as soon as QEMU **acknowledges** the QMP command, not when a
corresponding guest-level event fires (e.g. the guest actually finishing an ACPI shutdown) — a
guest can ignore that request forever, exactly like `virsh shutdown`.
