```java
public interface VirtualizationProvider {
    ProviderType type();
    ProviderCapabilities capabilities();
    List<VirtualMachine> listVirtualMachines();
    VirtualMachine getVirtualMachine(String id);
    Operation start(String id);
    Operation stop(String id);
    Operation reboot(String id);
    Operation shutdown(String id);
    Operation destroy(String id);
}
```

Not every provider supports every operation: check `capabilities()` first, or catch
`UnsupportedCapabilityException` (QEMU's lack of `destroy` is the concrete example above).

Asynchronous operations are represented explicitly, never hidden behind a blocking call:

```java
Operation operation = client.provider("production").start("100");
OperationStatus status = operation.await(Duration.ofMinutes(2));   // never throws on FAILED
if (status == OperationStatus.FAILED) {
    operation.error().ifPresent(e -> log.warn("start failed: {}", e.getMessage()));
}
```

Provider modules drive an `Operation` to completion via the producer-side `OperationHandle` —
consumers only ever see the read-only `Operation` view, so a caller holding a `VirtualMachine`'s
operation result cannot itself call `complete()`/`fail()`.

Every provider translates its own failures into the shared, provider-neutral exception hierarchy
(`AuthenticationException`, `AuthorizationException`, `ConnectionException`,
`ResourceNotFoundException`, `OperationException`, `UnsupportedCapabilityException`,
`ConfigurationException`) rather than leaking HTTP status codes or QMP error payloads — the
original cause is always preserved, secrets never are.
