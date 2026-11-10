A second, independent provider abstraction sits alongside `VirtualizationProvider`:

```
                VirtualizationClient
                       │
         ┌─────────────┴─────────────┐
         │                           │
         ▼                           ▼
   VirtualizationProvider       ImageProvider
   (workloads, per-name          (images, per-name
    ProviderRegistry)             ImageProviderRegistry)
```

`VirtualizationClient.provider(name)` and `.images(name)` are backed by two separate named
registries — an application injects either independently, or both. Only `virtualization-incus`
implements `ImageProvider` today (`IncusImageProvider`); Proxmox and QEMU have none yet.

### Core model (`virtualization-core`, `io.virtualization.sdk.core.image`)

| Type | What it is |
|---|---|
| `Image` | Provider-neutral image record: id, name, type, architecture, os/distribution/version, size, `createdAt`, free-form `metadata`. |
| `ImageId` | The identity a provider assigns to an *already-resolved* image (a fingerprint, a digest). |
| `ImageReference` | What a caller supplies to *locate* an image: `provider` + optional `remote` + `identifier` (e.g. `incus` / `images` / `ubuntu/24.04`). Not the same thing as `ImageId` — a reference may be an alias that still needs resolving. |
| `ImageType` | `CONTAINER`, `VIRTUAL_MACHINE`, `DISK`, `ISO`, `OCI`, `UNKNOWN`. |
| `ImageQuery` | Builder-style search filter: name, alias, architecture, os, distribution, version, type, remote, provider — all optional. |
| `ImageCapability` / `ImageCapabilities` | Same pattern as `Capability`/`ProviderCapabilities`: `LIST`, `INSPECT`, `SEARCH`, `PULL`, `DOWNLOAD`, `UPLOAD`, `DELETE`, `INSTANTIATE`, `SNAPSHOT`, `PUBLISH`. |
| `ImageSource` | Sealed: `LocalFileImageSource`, `InputStreamImageSource`, `URLImageSource`, `RemoteImageSource` — what `importImage` reads from. |
| `ImageDownload` | Streamed export handle (`stream()`, `contentLength()`, `checksum()`, `mediaType()`), `AutoCloseable`. |
| `ImagePullOperation` / `ImageImportOperation` / `CreateWorkloadOperation` | Extend the existing `Operation` (status/progress/error/await reused as-is) with what's specific to each: byte counts for pull/import, the resulting `Image` for import, the resulting workload id for create. |
| `WorkloadSpec` | Builder-style: name, type, image, architecture, `ComputeResources` (reused from the workload side), storage/networks/mounts/ports (free-form strings — no typed structure yet, nothing needs one), environment/metadata/labels, and a `ProviderOptions` escape hatch. |
| `ImageAvailabilityPolicy` | `REQUIRE_LOCAL`, `PULL_IF_MISSING` (default), `ALWAYS_REFRESH` — governs `VirtualizationProvider.createFromImage`. |

```java
public interface ImageProvider {
    String name();
    ImageCapabilities capabilities();
    List<Image> list();
    Optional<Image> get(ImageReference reference);
    List<Image> search(ImageQuery query);
    ImagePullOperation pull(ImageReference reference);              // default: throws UnsupportedCapabilityException
    ImageDownload download(ImageReference reference);                // default: throws UnsupportedCapabilityException
    void download(ImageReference reference, OutputStream out);       // default: streams download() into out
    ImageImportOperation importImage(ImageSource source);            // default: throws UnsupportedCapabilityException
}
```

`pull` and `download` are deliberately different operations: `pull` retrieves an image from a
remote **into the provider's own store** (nothing crosses back to the JVM); `download` **exports**
image bytes to the caller, streamed, never buffered in full. `VirtualizationProvider` gains the
matching create-from-image half:

```java
CreateWorkloadOperation createFromImage(ImageReference image, WorkloadSpec spec);                          // PULL_IF_MISSING
CreateWorkloadOperation createFromImage(ImageReference image, WorkloadSpec spec, ImageAvailabilityPolicy policy);
```

Both default to `UnsupportedCapabilityException`, same convention as the rest of
`VirtualizationProvider`.

### Incus implementation

`IncusImageProvider` covers `LIST`/`INSPECT`/`SEARCH`/`PULL`/`DOWNLOAD`/`UPLOAD`/`INSTANTIATE`
(not `DELETE`, not `SNAPSHOT`/`PUBLISH`). A few things worth knowing before relying on it:

- **Scoped to one remote.** An `IncusImageProvider` instance serves the local store of whatever
  Incus server its `IncusApiClient` talks to (default remote name `"local"`). Reaching another
  remote means talking to a different server — register one `IncusImageProvider` per remote you
  need, the same way multiple `IncusProvider`s get registered under different names.
- **`pull` never speaks simplestreams.** Incus's own built-in default remotes (`images:`,
  `ubuntu:`, `ubuntu-daily:`) use the simplestreams protocol, which this SDK does not implement.
  `pull` instead submits `{server, protocol, alias}` straight to the connected Incus server's
  `POST /1.0/images`, and **the Incus server itself** does the simplestreams fetch. One consequence:
  browsing/searching those public catalogs *before* a pull isn't supported — you pull by a known
  alias, you don't discover one through this SDK.
- **`download`'s checksum is the fingerprint**, which is accurate for a unified (single-file)
  image export — Incus computes the fingerprint as the export's own SHA-256. A split
  metadata+rootfs export (which this provider doesn't distinguish) would not match.
- **`ImageAvailabilityPolicy` in `createFromImage`**: same remote as the provider's own → resolved
  or `ResourceNotFoundException`, no policy changes that. A different, known remote:
  `REQUIRE_LOCAL` rejects outright; `PULL_IF_MISSING` (default) hands `{server, protocol, alias}`
  straight to the instance-create call and lets Incus fetch-or-reuse-cache itself, no extra round
  trip; `ALWAYS_REFRESH` calls `pull` explicitly first, then creates from the freshly-resolved
  fingerprint.

### CLI

See [Commands](CLI#commands) above for the full `image`/`workload` command reference.

### REST API

Exposed by `virtualization-spring-boot-autoconfigure` when `spring-boot-starter-web` is present
(see [Optional: REST API](Spring-Boot-Integration#optional-rest-api)):

| Method & path | |
|---|---|
| `GET /api/v1/images?provider=<name>` | list |
| `GET /api/v1/images/search?provider=<name>&q=...&distribution=...&...` | search |
| `GET /api/v1/images/{id}?provider=<name>` | get by reference (`{id}` = `remote:identifier`, may contain `/`) |
| `GET /api/v1/images/download/{id}?provider=<name>` | streamed export — note `download` comes *before* `{id}`, not after: Spring's `PathPattern` matcher only lets a multi-segment `{*id}` capture be the terminal element of a mapping |
| `POST /api/v1/images/pull` | body `{"provider","remote","identifier"}` |
| `POST /api/v1/images/import?provider=<name>` | raw `application/octet-stream` body, streamed straight into the provider |
| `POST /api/v1/workloads` | body `{"provider","name","type","image":{"remote","name"},"cpu","memoryMb","storage","networks","environment","providerOptions"}` |

`provider` is a required query param / JSON field everywhere, the same role it plays in the CLI.
`pull`/`import`/`workloads` are async `Operation`s at the SDK level but exposed **synchronously**
here: the controller awaits completion (5 minute bound) and returns the terminal state
(`{"id","status","progress","error"}`, plus the imported `Image`/created workload id where
relevant) in the response body. There is no polling endpoint yet. `DELETE /api/v1/images/{id}` is
not implemented (see [Known limitations](Known-Limitations)).
