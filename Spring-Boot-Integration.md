Add the starter:

```xml
<dependency>
  <groupId>io.virtualization.sdk</groupId>
  <artifactId>virtualization-spring-boot-starter</artifactId>
  <version>0.1.0-SNAPSHOT</version>
</dependency>
```

Configure providers in `application.yml` (same shape as the CLI's config file):

```yaml
virtualization:
  providers:
    production:
      type: proxmox
      endpoint: https://pve.example.com:8006
      token-id: root@pam!sdk
      token-secret: ${PROXMOX_TOKEN_SECRET}
```

Inject `VirtualizationClient` wherever you need it. `ProviderRegistry`, `ImageProviderRegistry`
and `VirtualizationClient` beans are all `@ConditionalOnMissingBean`, so defining your own bean of
any of the three (e.g. to build providers programmatically instead of from YAML) fully overrides
the auto-configuration for that bean:

```java
@Service
public class VmService {

    private final VirtualizationClient client;

    public VmService(VirtualizationClient client) {
        this.client = client;
    }

    public List<VirtualMachine> list() {
        return client.provider("production").listVirtualMachines();
    }
}
```

`client.images(name)` gives you the `ImageProvider` side the same way — same bean, independent
accessor, backed by its own `ImageProviderRegistry` (only `incus` providers get one so far):

```java
@Service
public class ImageService {

    private final VirtualizationClient client;

    public ImageService(VirtualizationClient client) {
        this.client = client;
    }

    public List<Image> list() {
        return client.images("containers").list();
    }
}
```

A third bean, `VpsManager`, is composed on top of `VirtualizationProvider` + `ImageProvider` — see
[VPS management](VPS-Management). Unlike `VirtualizationClient` it's **not** always present: it
only gets created once `virtualization.vps.provider` names one of your configured providers, so
inject it as `Optional<VpsManager>` rather than a hard dependency if your app should still start
without VPS support configured:

```yaml
virtualization:
  vps:
    provider: containers   # must name an entry under virtualization.providers
```

```java
@Service
public class VpsService {

    private final Optional<VpsManager> manager;

    public VpsService(Optional<VpsManager> manager) {
        this.manager = manager;
    }

    public List<Vps> list() {
        return manager.map(VpsManager::list).orElseGet(List::of);
    }
}
```

A complete runnable example lives in `virtualization-example-spring/` (`VmService` +
`ImageService` + `VpsService`, one `CommandLineRunner` each), run it with:

```bash
./mvnw -pl virtualization-example-spring -am spring-boot:run
```

DNS/domain/certificate beans follow the same "off unless configured" stance as `VpsManager`, but
opt in via an explicit flag rather than "some provider is named" — `DnsProviderRegistry` (and any
`AcmeProviderRegistry`) is always created, even empty, the same way `ProviderRegistry` is, but
`DomainManager`/`CertificateManager` beans (and their controllers) only appear when
`virtualization.domains.enabled=true` / `virtualization.certificates.enabled=true`:

```yaml
virtualization:
  dns:
    providers:
      cloudflare:
        type: mock             # only type today — see Known limitations
        zones: [example.com]
  domains:
    enabled: true
  certificates:
    enabled: true
    providers:
      letsencrypt:
        type: mock              # only type today — see Known limitations
        dns-provider: cloudflare # must name an entry under virtualization.dns.providers
```

```java
@Service
public class DomainService {

    private final DomainManager domainManager;

    public DomainService(DomainManager domainManager) {
        this.domainManager = domainManager;
    }

    public Domain register(String name) {
        return domainManager.register(name);
    }
}
```

Inject `DomainManager`/`CertificateManager` directly (not `Optional<...>`) if your app always
enables them; inject `Optional<DomainManager>`/`Optional<CertificateManager>` the same way
`VpsService` does for `VpsManager` if support is conditional on configuration.

### Optional: REST API

Add `spring-boot-starter-web` to your application (the autoconfigure module only depends on it
*optionally*, so a non-web app never pulls in a servlet container) and `/api/v1/images` +
`/api/v1/workloads` are exposed automatically — see [Image management](Image-Management) for the
full endpoint list. `/api/v1/vps` additionally activates once `virtualization.vps.provider` is set
(the `VpsController` bean is `@ConditionalOnBean(VpsManager.class)`) — see
[VPS management](VPS-Management). `/api/v1/domains` and `/api/v1/certificates` activate the same
way, gated on `virtualization.domains.enabled`/`virtualization.certificates.enabled` — see
[Domain, DNS & certificate management](Domain-DNS-and-Certificates). Set
`virtualization.web.enabled=false` to keep a web app's own endpoints from including this API
surface.

### Optional: OIDC login for your application

`virtualization-spring-security` is a **separate, optional** module, it is never pulled in by
the base starter. It secures your *application's own* HTTP endpoints (Okta or any other
standards-compliant OIDC provider); it has no knowledge of, and never touches, provider
credentials. Add it, plus your own `spring.security.oauth2.client.registration.*` configuration
and a `ClaimsToRoleMapper` bean if you want OIDC claims mapped onto Spring Security roles:

```java
@Bean
ClaimsToRoleMapper claimsToRoleMapper() {
    return claims -> claims.get("groups") instanceof List<?> groups
            ? groups.stream().map(g -> "ROLE_" + g).toList()
            : List.of();
}
```

See [Authentication architecture](Authentication-Architecture) for why this is deliberately
disconnected from provider authentication.
