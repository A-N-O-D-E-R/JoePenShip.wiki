Build once, then run the packaged JAR directly, it bundles every runtime dependency, no Maven
or classpath setup needed:

```bash
./mvnw -pl virtualization-cli -am package -DskipTests
java -jar virtualization-cli/target/virtualization-cli.jar --help
```

```
Usage: virtualization [-hV] [--config=<configPath>] [--output=<output>]
                      [--provider=<provider>] [COMMAND]
Manage virtual machines and images across Proxmox, Incus and QEMU providers.
      --config=<configPath>
                          Path to the provider configuration YAML file
                            (default: ~/.virtualization/config.yaml).
  -h, --help              Show this help message and exit.
      --output=<output>   Output format: TABLE, JSON, YAML (default: table).
      --provider=<provider>
                          Name of the configured provider to use.
  -V, --version           Print version information and exit.
Commands:
  provider  Inspect configured providers.
  vm        Manage virtual machines.
  image     Manage images.
  workload  Manage workloads (containers and VMs) created from images.
  vps       Manage VPSs: provider-neutral image + compute + storage + network + lifecycle.
```

### Configuring the CLI

The CLI reads provider configuration from `~/.virtualization/config.yaml` by default (override
with `--config <path>`). The shape is identical to the Spring Boot starter's configuration. See
[Provider configuration](Provider-Configuration) below for the full field reference per
provider type.

```yaml
# ~/.virtualization/config.yaml
virtualization:
  providers:
    production:
      type: proxmox
      endpoint: https://pve.example.com:8006
      token-id: root@pam!sdk
      token-secret: ${PROXMOX_TOKEN_SECRET}
    containers:
      type: incus
      endpoint: https://incus.example.com:8443
      client-cert-path: /etc/virtualization/incus-client-cert.pem
      client-key-path: /etc/virtualization/incus-client-key.pem
    local:
      type: qemu
      socket: /run/qemu/myvm.qmp
```

`${VAR}` references are substituted from the environment at load time; an unset variable fails
config loading with a clear error rather than silently embedding the literal `${VAR}` string.

### Commands

```
virtualization provider list [--output table|json|yaml]

virtualization vm list      --provider <name> [--output table|json|yaml]
virtualization vm get <id>  --provider <name> [--output table|json|yaml]

virtualization vm start    <id> --provider <name> [--wait|--no-wait] [--timeout <seconds>]
virtualization vm stop     <id> --provider <name> [--wait|--no-wait] [--timeout <seconds>]
virtualization vm reboot   <id> --provider <name> [--wait|--no-wait] [--timeout <seconds>]
virtualization vm shutdown <id> --provider <name> [--wait|--no-wait] [--timeout <seconds>]
virtualization vm destroy  <id> --provider <name> [--wait|--no-wait] [--timeout <seconds>]

virtualization image list                    --provider <name> [--output table|json|yaml]
virtualization image search [<query>]        --provider <name> [--distribution <d>] [--architecture <a>] [--os <os>] [--version <v>] [--type CONTAINER|VIRTUAL_MACHINE] [--remote <r>]
virtualization image get     <reference>     --provider <name>
virtualization image pull    <reference>     --provider <name> [--wait|--no-wait] [--timeout <seconds>]
virtualization image download <reference>    --provider <name> --file <path>
virtualization image import  <file>          --provider <name> [--wait|--no-wait] [--timeout <seconds>]

virtualization workload create --provider <name> --image <reference> --name <name> \
    [--type CONTAINER|VIRTUAL_MACHINE] [--cpu <n>] [--memory <mb>] \
    [--storage <spec>]... [--network <name>]... [--profile <p>] [--project <p>] \
    [--wait|--no-wait] [--timeout <seconds>]

virtualization vps create --provider <name> --image <reference> --name <name> \
    [--type CONTAINER|VIRTUAL_MACHINE] [--cpu <n>] [--memory-mb <mb>] [--disk-mb <mb>] \
    [--storage-pool <p>] [--volume-type <t>] \
    [--network <name>] [--ipv4 <addr>] [--ipv6 <addr>] [--hostname <name>] \
    [--ssh-key <key>]... [--cloud-init <doc>] [--location <l>] [--project <p>] \
    [--idempotency-key <key>] [--wait|--no-wait] [--timeout <seconds>]

virtualization vps list                        --provider <name> [--output table|json|yaml]
virtualization vps get       <id>               --provider <name> [--output table|json|yaml]
virtualization vps start     <id>               --provider <name> [--wait|--no-wait] [--timeout <seconds>]
virtualization vps stop      <id>               --provider <name> [--wait|--no-wait] [--timeout <seconds>]
virtualization vps restart   <id>               --provider <name> [--wait|--no-wait] [--timeout <seconds>]
virtualization vps shutdown  <id>               --provider <name> [--wait|--no-wait] [--timeout <seconds>]
virtualization vps destroy   <id>               --provider <name> [--wait|--no-wait] [--timeout <seconds>]
virtualization vps rebuild   <id> --image <reference> --provider <name> [--wait|--no-wait] [--timeout <seconds>]

virtualization domain list                                          [--output table|json|yaml]
virtualization domain get <domain>                                  [--output table|json|yaml]

virtualization dns zone list   --dns-provider <name>                [--output table|json|yaml]
virtualization dns record list   <zone> --dns-provider <name>       [--output table|json|yaml]
virtualization dns record create <zone> --dns-provider <name> --name <name> --type A|AAAA|CNAME|TXT|MX --value <value> [--ttl <seconds>] [--priority <n>]
virtualization dns record delete <zone> <id> --dns-provider <name>

virtualization certificate list                                     [--output table|json|yaml]
virtualization certificate get     <id>                             [--output table|json|yaml]
virtualization certificate request --domain <domain>... --provider <issuer> [--dns-provider <name>] [--challenge DNS_01] [--passphrase <pass>]
virtualization certificate renew   <id>
virtualization certificate revoke  <id>
virtualization certificate export  <id> [--cert <path>] [--chain <path>] [--private-key <path> --include-private-key --yes] [--passphrase <pass>]
```

VPS state doesn't live in memory across CLI invocations (there is no long-lived process) — it's
persisted to a JSON file next to the config file (`vps.json`, same directory as `--config`, or
`~/.virtualization/vps.json` by default), so `vps create` in one shell and `vps list`/`get` in the
next actually see each other. DNS records and certificate metadata follow the same pattern:
`dns record create`/`delete` persist to `dns-<provider-name>.json`, and `certificate request` (and
onward) to `certificates.json` — both next to `--config`. `domain list`/`domain get` are always
empty/`404`, though: nothing in this SDK (CLI, REST, or otherwise) yet calls `DomainManager.register`
— see [Known limitations](Known-Limitations).

Certificate *material* (private key, cert, chain) is never written as plaintext: `certificate
request`/`export` encrypt/decrypt it (AES/GCM, PBKDF2-derived key) in `certificates.enc`, next to
`--config`, using a passphrase from `--passphrase` or the `VIRTUALIZATION_CERTIFICATE_PASSPHRASE`
environment variable (preferred — a flag value can land in shell history). `certificate list/get/
renew/revoke` never touch that file and need no passphrase at all. `certificate export
--private-key <path>` additionally requires **both** `--include-private-key` and `--yes` — omitting
either refuses (exit code `2`) before any key material is read.

`<reference>` is `remote:identifier` (e.g. `images:ubuntu/24.04`) or a bare identifier when the
provider has no remote concept. `image delete` and `image aliases` are not implemented — see
[Known limitations](Known-Limitations).

`--provider` and `--output` are recognized at any position : both of these work identically:

```bash
virtualization --provider production vm list --output json
virtualization vm list --provider production --output json
```

Machine-readable output (`--output json` / `--output yaml`) always goes to **stdout only**;
errors and any logging go to **stderr**, so `vm list --output json | jq .` is always safe to
pipe. Exit codes are meaningful:

| Code | Meaning |
|---|---|
| `0` | success |
| `1` | other SDK-level failure |
| `2` | usage error (bad arguments, unknown command, missing `--provider`) |
| `3` | resource not found |
| `4` | provider does not support the requested capability |
| `5` | authentication/authorization failure against the provider |
| `6` | could not reach the provider (network/TLS failure) |
| `7` | invalid provider configuration |
