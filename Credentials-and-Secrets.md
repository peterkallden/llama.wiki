# Credentials and Secrets

Portable configuration should carry credential references, not secret values:

```text
credential reference -> host credential provider -> secret at execution time
```

The host owns lookup, injection, redaction and lifetime. Credentials for MCP,
network services and platform stores must not become model-visible tool
arguments, logs or persisted plan/resource content. Android and desktop hosts
may use their platform secure stores behind the same provider seam.
