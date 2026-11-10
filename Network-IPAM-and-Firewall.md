`virtualization-network` is a provider-neutral network/IPAM/firewall model, wired into
[VPS provisioning](Domain-DNS-and-Certificates)'s `VpsProvisioningService`
(auto-assigning an IP at create time), unlike Projects which remains standalone/unreferenced:

- **`Network`** (`id, name, description, createdAt`) — a named grouping of subnets and firewall
  rules. Two different networks may legitimately reuse the same CIDR range (they're isolated L2
  domains), so `Subnet` overlap is only rejected *within* a network, never across networks.
- **`Subnet`** (`id, networkId, cidr, gateway, createdAt`) — a CIDR block, validated at
  construction. `gateway` (if set) must fall inside the CIDR and is excluded from allocation.
- **`IpamService`** — `allocate(subnetId, ownerRef)` walks the subnet's usable host range (real
  IPv4 bit-math, not a string range: excludes the network and broadcast addresses, RFC 3021-aware
  for `/31`, a single address for `/32`) and hands out the first free one; `release(id)` is
  idempotent. IPv6 subnets can be created and stored, but `allocate` throws
  `UnsupportedOperationException` for them — iterating a `/64`-or-larger address space isn't
  practical.
- **`FirewallRule`** (`direction, protocol, portRangeStart/End, cidr, action, priority`) —
  scoped to a `Network`. **Modeled only**: no provider (Proxmox/Incus) in this SDK enforces these
  rules yet, the same "mapped in the domain model, no interface method yet" status this SDK
  already accepts for Proxmox LXC containers and Incus networks/storage/snapshots.

Unlike Projects, the default store is **durable**, not in-memory (`virtualization-network-store`'s
`JsonFileNetworkStore`, the Spring default) — losing allocation state on restart risks IPAM handing
out an address already live on a running VPS, a real conflict rather than merely inconvenient
state loss (the same reasoning `virtualization-iam-store` applies to IAM state). Like Projects,
there's no `virtualization.network.enabled` flag — a network needs no upstream provider
configuration to make sense, so it's always registered.

**VPS provisioning wiring**: `VpsProvisioningService` gained a 4th, additive constructor parameter
(`IpamService`) and a `provision(spec, profile, subnetId)` overload — it allocates an IP from
`subnetId`, injects it into the spec's `NetworkConfiguration` (via the new `VpsSpec.Builder.from`
copy-builder in `virtualization-vps`), then provisions as normal. The allocation is released if
VPS creation itself fails; it is **not** released if a later DNS/certificate step fails, since the
VPS (and its IP) already exists by then. This wiring is at the `VpsProvisioningService` library
level, not the plain `vps create` CLI/REST command — `VpsProvisioningService` itself isn't
CLI/REST-exposed yet either way (a pre-existing gap, unrelated to this increment).

CLI:

```
virtualization network list
virtualization network create --name <name> [--description <text>]
virtualization network get <id>
virtualization network delete <id>

virtualization subnet create --network <id> --cidr <cidr> [--gateway <ip>]
virtualization subnet list --network <id>
virtualization subnet get <id>
virtualization subnet delete <id>

virtualization ip allocate --subnet <id> [--owner <ref>]
virtualization ip release <id>
virtualization ip list --subnet <id>

virtualization firewall-rule create --network <id> --direction <INBOUND|OUTBOUND> --protocol <TCP|UDP|ICMP|ANY> [--port-range <start>-<end>] --cidr <cidr> --action <ALLOW|DENY> [--priority <n>]
virtualization firewall-rule list --network <id>
virtualization firewall-rule delete <id>
```

Each command requires the matching `network:*`/`network:subnets:*`/`network:ips:*`/
`network:firewall-rules:*` permission when IAM enforcement is enabled — see
[IAM & access control](IAM-and-Access-Control).

REST (permission-gated the same way, no separate enabled flag):

| Method & path | |
|---|---|
| `GET`/`POST /api/v1/networks` | list / create, body `{"name","description"}` |
| `GET`/`DELETE /api/v1/networks/{id}` | get / delete |
| `GET`/`POST /api/v1/networks/{networkId}/subnets` | list / create, body `{"cidr","gateway"}` |
| `GET`/`DELETE /api/v1/networks/{networkId}/subnets/{id}` | get / delete |
| `GET`/`POST /api/v1/networks/{networkId}/subnets/{subnetId}/ips` | list / allocate, body `{"ownerRef"}` |
| `DELETE /api/v1/networks/{networkId}/subnets/{subnetId}/ips/{id}` | release |
| `GET`/`POST /api/v1/networks/{networkId}/firewall-rules` | list / create |
| `DELETE /api/v1/networks/{networkId}/firewall-rules/{id}` | delete |
