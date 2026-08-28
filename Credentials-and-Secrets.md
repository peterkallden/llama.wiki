# Credentials and Secrets

## Provider credentials

Provider configuration names secret environment variables; it never contains
the secret itself and the model never receives a credential, authorization
header or token endpoint. This applies to both outbound MCP and OpenAPI, but
their authentication contracts are distinct. HTTP-MCP currently uses the
provider's bearer configuration and does not follow redirects. OpenAPI can use
bearer credentials or OAuth client credentials selected from the approved
OpenAPI `securitySchemes` entry.

For OAuth client credentials, the host obtains and caches a bounded token in
memory, applies the same HTTPS/private-network/no-redirect policy as the API
request, and keeps client credentials, tokens and token responses out of events,
logs and model context. Do not copy OpenAPI OAuth fields into MCP configuration.
See [OpenAPI Providers](OpenAPI-Providers) and [MCP Security](MCP-Security).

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
