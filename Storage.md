`virtualization-storage` is provider-scoped, unlike Network/Project/IAM — it's a thin,
provider-neutral `StorageProvider` seam (`StoragePool`/`Volume`/`VolumeSnapshot`) with exactly one
real implementation today, `IncusStorageProvider` (in `virtualization-incus`), talking to Incus's
real `/1.0/storage-pools` REST API. `--provider`/`?provider=` selects which configured backend to
use, the same role it already plays for `vm`/`image`/`vps`.

- **Storage pools are read-only** (list/get only) — pool lifecycle (create/delete) stays an
  infrastructure-admin operation done directly against the backend (`incus storage create`), since
  pool drivers (zfs/btrfs/dir/lvm/ceph, ...) have wildly different config requirements this SDK
  has no way to validate.
- **Only `custom` volumes are created** by this SDK — `Volume.type()` still models the backend's
  other volume kinds (`container`/`virtual-machine`/`image`) for read-fidelity when listing a
  pool's volumes, which may include instance-owned ones.
- **Volume snapshots** are fully supported: create/list/restore/delete. Incus's real restore
  mechanism is a `PUT` on the volume with a `restore` field, not a call on the snapshot —
  `IncusStorageProvider` follows that shape.
- `Volume.size()` is a raw backend size string (e.g. `"10GB"`), not a structured type — Incus
  itself only ever treats it as an opaque, suffix-parsed string.
- No "attach a volume to a running VPS" verb — `vps create`'s existing `--storage-pool`/
  `--volume-type` options already cover root-disk placement at create time (unrelated machinery,
  untouched by this module); a live-attach operation would need to touch
  `virtualization-vps`/`IncusProvider`'s instance-update path, not implemented.

CLI:

```
virtualization storage-pool list --provider <name>
virtualization storage-pool get <name> --provider <name>

virtualization volume list --pool <pool> --provider <name>
virtualization volume get <name> --pool <pool> --provider <name>
virtualization volume create <name> --pool <pool> --provider <name> [--content-type filesystem|block] [--size <size>]
virtualization volume delete <name> --pool <pool> --provider <name>
virtualization volume resize <name> --pool <pool> --provider <name> --size <size>

virtualization volume snapshot list --volume <name> --pool <pool> --provider <name>
virtualization volume snapshot create <snapshot-name> --volume <name> --pool <pool> --provider <name>
virtualization volume snapshot restore <snapshot-name> --volume <name> --pool <pool> --provider <name>
virtualization volume snapshot delete <snapshot-name> --volume <name> --pool <pool> --provider <name>
```

Each command requires the matching `storage:pools:*`/`storage:volumes:*` permission when IAM
enforcement is enabled — see [IAM & access control](IAM-and-Access-Control).

REST (permission-gated the same way, no separate enabled flag — availability is purely a function
of whether the selected `?provider=` implements `StorageProvider`):

| Method & path | |
|---|---|
| `GET /api/v1/storage/pools?provider=x` | list |
| `GET /api/v1/storage/pools/{pool}?provider=x` | get |
| `GET`/`POST /api/v1/storage/pools/{pool}/volumes?provider=x` | list / create, body `{"name","contentType","size","config"}` |
| `GET`/`DELETE /api/v1/storage/pools/{pool}/volumes/{name}?provider=x` | get / delete |
| `POST /api/v1/storage/pools/{pool}/volumes/{name}/resize?provider=x` | resize, body `{"size"}` |
| `GET`/`POST /api/v1/storage/pools/{pool}/volumes/{name}/snapshots?provider=x` | list / create, body `{"name"}` |
| `POST /api/v1/storage/pools/{pool}/volumes/{name}/snapshots/{snapshot}/restore?provider=x` | restore |
| `DELETE /api/v1/storage/pools/{pool}/volumes/{name}/snapshots/{snapshot}?provider=x` | delete |
