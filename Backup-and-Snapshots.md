Module: `virtualization-backup` (package `io.virtualization.sdk.backup`). Depends only on
`virtualization-core`. Pure Java, no framework dependency.

A provider-neutral model for instance snapshots and exportable backups. **No backend implements
`BackupProvider` yet**, and it is not wired into the CLI, the Spring auto-configuration or the REST
API — it is a seam for a future provider module (Incus first), the same way
[Storage](Storage) and [Load Balancing](Load-Balancing) started.

## Core model

| Type | What it is |
|---|---|
| `Snapshot` | `record Snapshot(String instanceId, String name, boolean stateful, Instant createdAt)` — a point-in-time snapshot. `stateful` means the snapshot includes runtime memory state. |
| `Backup` | `record Backup(String instanceId, String name, Instant createdAt, Instant expiresAt)` — an exportable backup. `expiresAt` is nullable (no expiry). |
| `BackupProvider` | The backend interface (see below). |
| `BackupProviderRegistry` | Immutable, named registry of `BackupProvider`s. Mirrors `StorageProviderRegistry`. |

`instanceId` is the **raw provider-native identifier** (what `Vps.workloadId()` returns), not a
typed `VpsId` — this keeps the module independent of `virtualization-vps`.

Both records validate on construction: `instanceId`, `name` and `createdAt` must be non-null and
`name` must not be blank (`IllegalArgumentException` / `NullPointerException` otherwise).

## `BackupProvider`

```java
public interface BackupProvider {
    List<Snapshot> listSnapshots(String instanceId);
    Snapshot createSnapshot(String instanceId, String name, boolean stateful);
    void restoreSnapshot(String instanceId, String name);
    void deleteSnapshot(String instanceId, String name);

    List<Backup> listBackups(String instanceId);
    Backup createBackup(String instanceId, String name, Instant expiresAt);
    InputStream downloadBackup(String instanceId, String name);   // caller closes the stream
    void deleteBackup(String instanceId, String name);
}
```

Every method throws `ResourceNotFoundException` (from `virtualization-core`) when the instance —
or, for restore/delete/download, the named snapshot or backup — is unknown.

## Registry

```java
BackupProviderRegistry registry = new BackupProviderRegistry(Map.of("incus", myIncusBackupProvider));
BackupProvider provider = registry.get("incus");   // ConfigurationException if unknown name
Map<String, BackupProvider> all = registry.all();
```

The constructor rejects blank provider names and `null` providers, and copies the map
(immutable afterwards).

## Implementing a backend

1. Create a module depending on `virtualization-backup` and your backend client
   (e.g. `virtualization-incus`).
2. Implement `BackupProvider`, translating backend errors into the `virtualization-core`
   exception hierarchy (see [Provider Architecture](Provider-Architecture)).
3. Register it in a `BackupProviderRegistry`.

See the [Extension Guide](Extension-Guide) for the general pattern.
