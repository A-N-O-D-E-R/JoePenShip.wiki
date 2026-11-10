`virtualization-loadbalancer` is provider-scoped like Storage, not SDK-internal bookkeeping like
Network/Project/IAM — a thin `LoadBalancerProvider` seam with one real implementation,
`CaddyLoadBalancerProvider` (in `virtualization-caddy`), talking to
[Caddy](https://caddyserver.com)'s real admin REST API (JSON over HTTP, default
`http://localhost:2019`, no auth on loopback by default). `--provider`/`?provider=` selects which
configured load balancer backend to use — a **separate namespace** from the VM/storage
`--provider` (resolved against `virtualization.loadbalancers.providers.*`, not
`virtualization.providers.*`, since Caddy isn't a compute/image/storage backend), even though the
flag name is reused.

- **One `LoadBalancer` = one Caddy HTTP server** (`apps.http.servers.<name>`) — a set of listen
  addresses (`:443`, ...) fronting host-matched `Route`s. `LoadBalancer.name()` is the identifier;
  no separate generated id, matching `StoragePool`'s name-keyed shape.
- **One `Route` = one virtual-host reverse-proxy rule** within a load balancer: requests matching
  `Host: <host>` are proxied across a list of `Backend`s (`host:port` upstreams). Updating a
  route's backends (`route update`) replaces the list wholesale — no separate add/remove-backend
  operations.
- **Full config ownership, not incremental patching**: every mutating call reads the whole current
  Caddy config, mutates it in memory, and `POST /load`s the entire document back (Caddy validates
  and atomically swaps it). This assumes the provider is the **sole owner** of the target Caddy
  instance's config — the same "don't try to coexist with hand-edited state" stance `JsonFile*`
  stores take elsewhere in this SDK, not a general-purpose Caddy config editor.
- **Standalone** — nothing in `VpsProvisioningService`/`VpsProvisioningProfile` changed. A VPS is
  added to a load balancer's backend pool as an explicit separate step, the same way Network/
  Storage resources are managed independently of provisioning.

CLI:

```
virtualization load-balancer list --provider <name>
virtualization load-balancer create <name> --listen <addr> [--listen <addr> ...] --provider <name>
virtualization load-balancer get <name> --provider <name>
virtualization load-balancer delete <name> --provider <name>

virtualization route list --load-balancer <name> --provider <name>
virtualization route create <host> --load-balancer <name> --backend <host:port> [--backend <host:port> ...] [--health-check-path <path> --health-check-interval <seconds> --health-check-timeout <seconds>] --provider <name>
virtualization route get <host> --load-balancer <name> --provider <name>
virtualization route update <host> --load-balancer <name> --backend <host:port> [...] [health-check opts] --provider <name>
virtualization route delete <host> --load-balancer <name> --provider <name>
```

Each command requires the matching `loadbalancer:*`/`loadbalancer:routes:*` permission when IAM
enforcement is enabled — see [IAM & access control](IAM-and-Access-Control).

REST (permission-gated the same way, no separate enabled flag):

| Method & path | |
|---|---|
| `GET`/`POST /api/v1/load-balancers?provider=x` | list / create, body `{"name","listenAddresses"}` |
| `GET`/`DELETE /api/v1/load-balancers/{name}?provider=x` | get / delete |
| `GET`/`POST /api/v1/load-balancers/{name}/routes?provider=x` | list / create, body `{"host","backends","healthCheck"}` |
| `GET`/`PUT`/`DELETE /api/v1/load-balancers/{name}/routes/{host}?provider=x` | get / replace / delete |
