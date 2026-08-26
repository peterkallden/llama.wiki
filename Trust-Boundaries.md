# Trust Boundaries

```text
user
  -> client / UI
  -> host / daemon
  -> common runtime
  -> validated tool boundary
  -> OS, sandbox, store or external provider
```

Model output, uploaded resources, remote MCP results, network peers, generated
artifacts and workspace commands are untrusted. The host is the authority at
each boundary: it resolves identity, capability, scope, credentials and
limits before work crosses to the next layer.
