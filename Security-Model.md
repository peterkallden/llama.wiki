# Security Model

Security in `llama-agent` starts with one rule: the model may propose work, but
the host decides whether that work is allowed and how it is performed. The
daemon is therefore a policy boundary, not a thin pipe between a prompt and an
operating-system command.

## What this gives a deployment

When the host is configured deliberately, this model gives an operator a way
to use an LLM without making its text output equivalent to host authority.
The protections are concrete, but conditional: each depends on the selected
transport, profile, store, credential source and execution backend.

| A deployment needs to know | What the model provides | What the operator must still choose |
| --- | --- | --- |
| Can a prompt invoke any executable? | No. A model can call only tools in the resolved effective tool view, and their arguments are validated at dispatch. | The enabled profile, capabilities, write policy and confirmation rules. |
| Can a caller select another user's data or a broader project? | Not through an authenticated daemon boundary. The host binds caller identity, namespace and project rather than trusting request fields. | Authentication and a meaningful namespace/project policy for every exposed transport. |
| Does an upload become a free filesystem path? | No. Resources are passed as scoped references and are materialized through an authorized store/workspace boundary. | Store locations, retention, read authority and upload-size policy. |
| Can a tool silently escape to the host when a sandbox is absent? | No for sandbox-required operations: an unavailable backend returns a typed failure rather than an unsandboxed fallback. | Whether an operation is permitted locally, requires a sandbox, and which backend/image/mount policy is trusted. |
| Can a provider or model read a token from the prompt context? | Credentials are resolved by the host at the provider/transport boundary and are not part of the model tool schema. | Credential provider, rotation, redaction and deployment secret management. |
| Can one request consume unlimited work? | Deadlines, cancellation, queue, inference, tool and result-size limits bound normal execution paths. | Values appropriate for the host capacity and an outer network/rate-limit policy. |

This is a least-authority framework: granting a capability, mounting a
directory, exposing a listener or configuring a remote provider is an explicit
host decision. It is never implied by a model answer, a tool name or a client
request.

## How a request crosses the boundary

```mermaid
flowchart TD
    A[User, client or MCP caller] --> B[Daemon boundary]
    B --> C[Host binds caller identity, scope and limits]
    C --> D[Host resolves profile, capabilities and credentials]
    D --> E[Runtime validates request, references and schema]
    E --> F{Operation authorized?}
    F -- no --> G[Typed policy or validation failure]
    F -- yes --> H[Approved tool, store, provider or sandbox]
    H --> I[Bounded result, events and terminal response]
```

The client supplies a request; it does not supply authority. On an
authenticated transport, host configuration binds the request to a namespace,
project, session, tool profile, resource authority, timeouts and result limits
before the runtime can act on it. Local stdio administration is a separate,
trusted-process boundary and must not be exposed as though it carried remote
caller identity.

## What is trusted?

The host configuration, credential provider, resolved policy and store/sandbox
implementations are trusted computing-base components. They are responsible
for interpreting identity and enforcing the final decision.

Treat the following as untrusted input, even when it looks well formed:

- model files and model output;
- user prompts and uploaded resources;
- remote MCP providers and their returned content;
- configured OpenAPI endpoints and their returned API content;
- network peers and browser clients;
- workspace commands and generated artifacts.

Untrusted content can be useful evidence or input. It is never permission to
read a new resource, call a new tool, expand a network scope or disclose a
credential.

## What this model does not guarantee

The model is not a claim that every deployment is secure by default. In
particular:

- A local process is **not** a sandbox. It runs with the daemon host's normal
  user, filesystem and network authority unless a separate operating-system
  control restricts it.
- A reverse proxy can terminate TLS and limit network access, but it does not
  replace daemon authentication, caller scope binding or tool policy.
- Remote MCP output, OpenAPI responses, retrieved web content and generated
  artifacts remain untrusted data. Bounded transport does not make their claims
  correct or safe to execute.
- An unauthenticated listener, a broad writable mount, a permissive tool
  profile or an unrestricted external provider deliberately widens the trust
  boundary. The framework cannot make such a choice safe by itself.
- Timeouts and result limits reduce ordinary resource exhaustion; they are not
  a complete denial-of-service defence against a hostile network or an
  overloaded host.

Read the guarantees as enforcement mechanisms, not as a substitute for host
hardening, patching, identity management, backups or incident response.

## Decisions an operator must make

Before exposing a daemon, make the following choices explicit and reviewable:

| Area | Decision | Where to continue |
| --- | --- | --- |
| Caller identity | Which listener is exposed, how callers authenticate, and which caller policy is bound to each identity. | [Network Security](Network-Security), [MCP Security](MCP-Security) |
| Tool authority | Which profile and capabilities are available, whether writes require confirmation, and which external tools are imported. | [Tool Authority](Tool-Authority), [Configuration and Capabilities](Configuration-and-Capabilities) |
| Data authority | Namespace/project mapping, resource retention, workspace roots and backup/access policy. | [Resource Security](Resource-Security), [Persistence and Data Protection](Persistence-and-Data-Protection) |
| Execution | Whether work is local or sandboxed, plus image, mount, network and cleanup policy. | [Sandbox and Execution](Sandbox-and-Execution) |
| Secrets | Where credentials live, how they are injected, logged and rotated. | [Credentials and Secrets](Credentials-and-Secrets) |
| Operations | Limits, readiness, logging/redaction, upgrades and incident handling. | [Deployment](Deployment), [Logging and Tracing](Logging-and-Tracing) |

## What does the host decide?

The host owns credentials, resource authorities, capabilities, profiles and
transport authentication. It also selects the execution backend, such as no
sandbox, a local constrained backend, Docker/Podman, Kubernetes or LXC.
Network access, filesystem access, subprocesses, memory scope and sandbox
backends must be explicit configuration rather than model-selected defaults.

The result is an immutable effective tool view for the running instance. The
model sees only a compact description of that view. A client or model cannot
override it at the daemon boundary.

## What happens when a request is denied?

Tool arguments, resource locators and references are bounded and validated
before execution. If the request is malformed, outside scope, not in the active
profile or above a configured limit, the host returns a typed validation,
policy, not-found or limit failure. It must not fall back to a broader profile,
an arbitrary filesystem path or unsandboxed host execution.

Cancellation, deadlines and result-size limits are also security controls: they
bound the amount of work an authenticated caller or a model-directed flow can
consume.

## MCP and delegated work

Remote MCP providers and agent-to-agent delegation are opt-in. They use the
same profile, scope and result limits as other tools, plus transport
authentication and provider-specific policy. Provider output is data to be
validated; it cannot grant the provider access to local credentials or widen
the originating caller's authority.

## Generation endpoint and app-display boundaries

An explicit [HTTP inference profile](HTTP-Inference) can send prompts, projected schemas
and later tool results to a trusted remote model endpoint. Tools/resources remain local
and host-authorized, but disclosure to that endpoint is a separate operator decision.
Endpoint credentials use environment references; transport capability flags do not relax
local schema or action validation.

Unapproved drafts and review metadata are display state, not automatically accepted model
history. Positive-only concept captures and graph descriptions also remain experimental
or proposed material; neither can self-certify behavioral truth or grant authority.

## A practical reading order

Use this page for the overall promise. Then follow the boundary that matches
the change or risk under review:

1. [Trust Boundaries](Trust-Boundaries) — where authority is rebound rather
   than passed through;
2. [Tool Authority](Tool-Authority) — why a registered tool may still be
   unavailable or denied;
3. [Resource Security](Resource-Security) and
   [Persistence and Data Protection](Persistence-and-Data-Protection) — how
   data remains scoped;
4. [Sandbox and Execution](Sandbox-and-Execution) — what isolation a selected
   backend does and does not enforce;
5. [MCP Security](MCP-Security) and [Network Security](Network-Security) — how
   external callers and providers cross the daemon boundary;
6. [OpenAPI Providers](OpenAPI-Providers) — how configured APIs become bounded
   tools and scoped data;
7. [Threat Model](Threat-Model) and
   [Verification and Limitations](Verification-and-Limitations) — remaining
   threats and the current evidence level.

## Source home

- [Host configuration and policy assembly](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/host)
- [Caller policy and MCP authentication](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/mcp/agent-mcp-auth.h)
- [Daemon scope binding](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/daemon/agent-daemon-scope.h)
- [Tool contracts, catalog and authority boundary](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent/tooling)
- [Sandbox contracts and fail-closed unavailable backend](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/sandbox/sandbox-runtime.h)
