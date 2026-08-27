# Credentials and Secrets

Portable configuration should carry credential references, not secret values:

```mermaid
flowchart LR
    A[Credential reference] --> B[Host credential provider]
    B --> C[Secret at execution boundary]
```

The host owns lookup, injection, redaction and lifetime. Credentials for MCP,
network services and platform stores must not become model-visible tool
arguments, logs or persisted plan/resource content. Android and desktop hosts
may use their platform secure stores behind the same provider seam.

## How a credential is used

The configuration names a reference such as an environment-backed or
platform-backed credential. The host resolves that reference only when an
authorized adapter needs it, injects it into the provider or transport boundary,
and redacts it before diagnostics leave that boundary. The runtime and model
receive neither the secret value nor a fallback path to retrieve it.

## What should operators avoid?

Do not put tokens in tool arguments, package files, prompts, resource content,
plans or committed example configuration. Rotate a credential by changing the
host secret source and restarting or reloading only through the documented host
lifecycle; do not ask a model to repair or repeat the value.
