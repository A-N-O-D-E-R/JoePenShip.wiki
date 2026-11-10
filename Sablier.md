Modules: `sablier-core` (package `io.sablier.core`) and `sablier-incus` (package
`io.sablier.incus`).

Sablier is **scale-to-zero workload activation**: a workload (container or VM) is started on
demand when a session asks for it, kept running while at least one session claims it, and stopped
again once the last session ends — but only if Sablier started it in the first place.

`sablier-core` is pure Java and does **not** depend on `virtualization-core`; it has its own
`Operation`, exception hierarchy and domain model. Provider modules (`sablier-incus` today;
Docker/Podman/Proxmox later) and consumer modules depend on it, never the reverse. There is no CLI
command, Spring auto-configuration or REST endpoint for Sablier yet — it is a library API.

## Core model (`sablier-core`)

| Type | What it is |
|---|---|
| `Workload` | `record Workload(id, name, type, state, group, project, location)` — a provider-neutral container/VM. `project` is the provider namespace (e.g. Incus project), `group` is Sablier's own activation grouping, `location` is the optional cluster member. |
| `WorkloadType` | `CONTAINER` or `VIRTUAL_MACHINE`. |
| `WorkloadState` | `UNKNOWN`, `STOPPED`, `STARTING`, `RUNNING`, `READY`, `STOPPING`, `ERROR`. |
| `WorkloadGroup` | A group name plus the workloads discovered under it. |
| `WorkloadMetadata` | Provider-neutral activation metadata: `enabled`, `group`, optional `defaultDuration`, optional `readinessCheck` spec. |
| `WorkloadProvider` | Backend interface (below). |
| `Session` | `record Session(id, group, Optional<workloadId>, createdAt, expiresAt, status)` — a claim on a workload group for a bounded duration. |
| `SessionStatus` | `STARTING`, `ACTIVE`, `EXPIRING`, `EXPIRED`, `TERMINATED`, `FAILED`. `isTerminal()` is true for the last three. `STARTING`/`EXPIRING` are reserved, not assigned yet. |
| `SessionRequest` | `record SessionRequest(String group, Duration duration)` — e.g. `{"group":"media","duration":"30m"}`. |
| `SessionPolicy` | `record SessionPolicy(Duration defaultDuration, Duration maxDuration)` — every session's `expiresAt` is clamped to `createdAt + maxDuration`. |
| `SessionRepository` / `InMemorySessionRepository` | Session persistence; in-memory implementation shipped. |
| `SessionManager` | Orchestrates the session lifecycle (below). |
| `ReadinessChecker`, `ReadinessCheckers`, `ReadinessPolicy`, `ReadinessAwaiter` | "Running" is not "ready": readiness probing (below). |

### `WorkloadProvider`

```java
public interface WorkloadProvider {
    String name();
    Workload get(String id);                 // WorkloadNotFoundException if unknown
    List<Workload> list();
    List<Workload> findByGroup(String group);
    Operation start(String id);
    Operation stop(String id);
    WorkloadState state(String id);
    ReadinessStatus readiness(String id);
}
```

## Session lifecycle

```java
SessionManager sessions = new SessionManager(
        provider,                                   // a WorkloadProvider
        new InMemorySessionRepository(),
        new SessionPolicy(Duration.ofMinutes(30), Duration.ofHours(4)),
        ReadinessPolicy.defaults());                // 60s timeout, 2s poll, 30 attempts

Session s = sessions.createSession(new SessionRequest("media", Duration.ofMinutes(30)));
sessions.extendSession(s.id(), Duration.ofMinutes(15));
sessions.getSession(s.id());
sessions.terminateSession(s.id());   // or expireSession(id)
```

`createSession`:

1. Resolves the group via `findByGroup` — `WorkloadNotFoundException` if empty. **V1 activates
   only the first workload in the group**; whole-group activation is a later phase.
2. If no session currently claims the workload and it is not `RUNNING`/`READY`, starts it, blocks
   on the start `Operation`, then waits for readiness (`ReadinessAwaiter` + `ReadinessPolicy`).
   A failed start or a workload that never becomes ready throws `OperationException`.
3. If the workload was already running, it attaches without waiting and remembers that Sablier
   did **not** start it — such a workload is never stopped by Sablier.
4. Increments the workload's active-session count and returns an `ACTIVE` session.

When the last session for a workload ends (`terminateSession`/`expireSession`, both idempotent),
the workload is stopped if Sablier started it; a failed stop is logged at WARN, not thrown.

**No expiry scheduler yet:** nothing calls `expireSession` automatically when `expiresAt` passes —
the caller must do it.

**Concurrency:** a per-workload lock serializes start/stop decisions for one workload without
blocking other workloads. It is a single-JVM lock — no distributed coordination.

**Blocking:** `createSession` blocks until the workload is started and ready. Making an HTTP API
non-blocking is left to a future REST layer.

## Readiness

`ReadinessPolicy(timeout, pollInterval, maxAttempts)` bounds every wait three ways so it can
never loop forever. `ReadinessCheckers` builds a checker:

| Factory | Checker |
|---|---|
| `ReadinessCheckers.stateOnly()` | Ready when the provider reports the workload running. |
| `ReadinessCheckers.fromSpec("http://host:8096/health", timeout)` | HTTP check (`http://` or `https://`). |
| `ReadinessCheckers.fromSpec("host:5432", timeout)` | TCP connect check. |

`host:port` splits on the last `:`, so bare IPv6 literals are not supported — use a hostname or
IPv4 address. Invalid specs throw `IllegalArgumentException`.

## Incus adapter (`sablier-incus`)

`IncusWorkloadProvider` (`NAME = "incus"`) wraps a `virtualization-incus` `IncusProvider`, scoped
to a single Incus project:

```java
WorkloadProvider provider = new IncusWorkloadProvider(incusProvider, "default", Duration.ofSeconds(5));
```

Opt instances in with Incus config keys (`SablierMetadata`):

```bash
incus config set jellyfin user.sablier.enable=true
incus config set jellyfin user.sablier.group=media
incus config set jellyfin user.sablier.duration=PT30M                        # optional, ISO-8601
incus config set jellyfin user.sablier.readiness-check=http://jellyfin:8096  # optional, or host:port
```

- **Discovery:** only instances with `user.sablier.enable=true` **and** a non-blank
  `user.sablier.group` are visible to `list`/`findByGroup`/`get`/`readiness`. Enabled but
  missing a group logs a WARN and is ignored. An invalid `user.sablier.duration` logs a WARN and
  is ignored.
- `start`/`stop`/`state` work on any instance by name, enabled or not.
- **Identity:** a workload id is just the Incus instance name. For several Incus projects,
  register one `IncusWorkloadProvider` per project.
- Both containers and VMs are searched for a given id.
- **Readiness:** uses `user.sablier.readiness-check` if set (HTTP/TCP), otherwise state-only.

Configure the underlying `IncusProvider` as described in
[Provider Configuration](Provider-Configuration#incus).
