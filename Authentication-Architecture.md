Two authentication layers are completely independent, by design:

```
     Human user
        |
        | OIDC / Okta login  (virtualization-spring-security, optional)
        v
  Your Spring Boot application
        |
        | virtualization.providers.<name>.*  (static, app-wide)
        |
        v
  Proxmox API token / Incus client certificate / QEMU QMP socket
```

An authenticated user's OIDC access token is **never** forwarded to a provider backend, and a
provider credential is never derived from who is logged into the application. `ProxmoxCredentials`
and `IncusTlsCredentials` are provider-specific, live in their own provider modules, and are
configured once for the whole application, not per user. If you need per-user provider access
control, build it as an authorization layer in your own application (e.g. checking the
authenticated user's roles before calling `client.provider(name)`), `virtualization-core` has no
opinion on it.
