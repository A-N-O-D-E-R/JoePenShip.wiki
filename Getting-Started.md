## Requirements

- **Java 25** (the build fails fast on anything older: `maven.compiler.release=25`)
- **Maven** or just the bundled wrapper, no local Maven install required:
  ```bash
  ./mvnw --version
  ```

## Building

From a clean checkout:

```bash
./mvnw clean verify
```

This compiles every module, runs the full test suite (245+ tests), and packages every module
including the CLI's self-contained JAR and the Spring example's repackaged JAR. **No external
services are required**: Proxmox, Incus, QEMU, and Docker are never touched by the default test
suite. Every provider module tests against an in-process fake server instead (a plain-HTTP
`HttpServer` for Proxmox/Incus, a fake QMP server over TCP and a real loopback AF_UNIX socket for
QEMU).

```bash
./mvnw -o clean verify   # fully offline, once dependencies are cached
```
