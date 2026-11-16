# Tools and capabilities

Tools are host-owned and exposed through a resolved profile. The profile binds
capabilities, policy and the model-facing catalog into an immutable view for a
daemon instance. Client requests cannot select or widen that authority.

Tool families currently cover runtime actions, workspace/developer operations,
data and datasets, memory and plans, resources and document processing, plus
configured external providers. Schema normalization and argument validation
happen before dispatch, including on provider paths.

The host can intentionally expose no tool, a restricted profile or a broader
configured profile; absence is safer than an implicit fallback.

For the complete built-in inventory, see [Tool reference](Tool-Reference): 104 definitions
in 23 name families at the reviewed source revision, with purpose, principal arguments,
results and family-level requirements. Configured MCP/OpenAPI tools extend that list.

## Tool providers

The provider is the boundary that supplies tool definitions and knows how to
reach their executor. All providers resolve into the same host-owned tool view;
the model and planner do not need a different contract for each provider.

| Provider | Where definitions come from | Where execution goes | Main design property |
| --- | --- | --- | --- |
| Native | Built-in catalog definitions and host adapter bindings | In-process agent adapters with injected host services | The normal path for portable agent semantics and local capabilities. |
| MCP | Discovery from an enabled external MCP server over stdio or Streamable HTTP | The configured remote server through the MCP client | Remote tools remain provider-owned and are filtered by provider and host policy. |
| OpenAPI | Host-selected OpenAPI specification and filtered HTTP operations | Host-owned bounded HTTP executor | API operations become ordinary tools; URL, method, headers, credentials and limits remain host-owned. |

The providers are composable, not interchangeable. Native tools need catalog
membership, an executor binding and an allowed profile. MCP tools are
discovered at provider startup and exposed under a host-generated name.
OpenAPI operations are derived from a host-selected specification and exposed
only after method/access classification and schema validation. All three pass
through the same authority, scope, family-routing, compact-projection and
dispatch checks.

```mermaid
flowchart TD
    N["Native provider\ncatalog + adapter bindings"] --> V["Resolved host tool view"]
    M["MCP provider\ndiscovery + remote client"] --> V
    O["OpenAPI provider\nspec + HTTP executor"] --> V
    V --> P["Profile, capability and caller policy"]
    P --> F["Family routing and compact model projection"]
    F --> X["One validated runtime dispatch path"]
```

Provider-specific pages describe the details: [MCP](MCP) covers inbound and
outbound MCP, and [OpenAPI Providers](OpenAPI-Providers) covers API operation
classification, authentication, network policy and result materialization.
Provider availability is reported by host readiness; an optional provider can
be degraded without making unrelated native tools unavailable, while a
required provider can block readiness.

## Catalog profiles and workspace families

`all-configured` dynamically resolves enabled native catalog definitions; restricted
profiles retain their intended membership. Newly registered tools still need executor
bindings, capabilities and caller policy. Current native families also cover
[source analysis](Source-Code-Analysis), [project graph proposals](Project-Context-Graph),
[investigation](Investigation-Workspace), documents and read-only prediction inspection.
First-party app-only writes are distinct from model-visible tools.

## How a tool call works

```mermaid
flowchart LR
    A[Model proposes semantic tool call] --> B[Schema and reference validation]
    B --> C{In effective tool view?}
    C -- no --> D[Policy failure]
    C -- yes --> E[Host adapter and backend check]
    E --> F[Bounded execution]
    F --> G[Typed result and observation]
```

The model does not execute shell commands or provider calls directly. It emits
a structured proposal against the compact tool contract. The runtime validates
the shape; the host validates authority, scope and backend availability; the
adapter performs the mechanics only after those checks succeed.

## What does a tool result mean?

Results are typed observations with bounded summaries, identifiers and
provenance. A successful call can inform a later plan step, but raw provider or
process output is not automatically trusted evidence and is not copied without
limits into the next prompt. Failure, timeout and cancellation are also typed
outcomes that planning or reflection may consider.

## Synchronous by default; async by explicit capability

Most tool calls are synchronous from the turn's point of view: the runtime
validates a proposal, calls the selected tool and only then advances the plan.
That makes the resulting observation, plan state and event order easy to
reason about.

The tool runtime also has an opt-in async contract for a specifically exposed
tool: `begin`, `poll` and `cancel`. Native and MCP tool views can use it to
run a bounded call in a separate future and return a stable operation id. This
does not make every tool async, and it does not make an MCP provider's own
protocol inherently asynchronous.

```mermaid
flowchart TD
    A[Approved tool proposal] --> B{Named for async execution?}
    B -- no: normal case --> C[Execute inside current turn]
    C --> D[Typed terminal observation]
    B -- yes: explicit host setup --> E[Begin operation with id and deadline]
    E --> F[Poll pending operation]
    F --> G{Ready, cancelled or timed out?}
    G -- ready --> D
    G -- pending --> F
    G -- cancelled/failed --> H[Typed terminal failure]
```

At present the ordinary daemon and CLI tool contexts do not enable named tools
for that async path, and the main agent loop uses its synchronous execution
method. Async support should therefore be understood as a tested provider and
runtime seam, plus a design direction for long-running or remote work, rather
than a blanket promise that tools never occupy a turn worker.

Cancellation is cooperative: the runtime propagates the request and deadline,
but a native implementation, subprocess or remote provider must observe them.
Tool authors should make that behavior explicit, especially for network calls
and operations with side effects.

## Adding or exposing a tool

A new tool needs a semantic contract, explicit capability, bounded input/output
rules, authority and scope checks, cancellation/deadline behavior, and tests
for both successful and denied execution. See [Adding a Tool](Adding-a-Tool).

## Source home

- [Portable tooling contracts and catalog](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent/tooling)
- [Host tool-runtime adapter](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/tooling)
- [Host profile and capability configuration](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/host)
- [Portable tool runtime contract](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/runtime/agent-tool-runtime.h)
- [Native and MCP tool provider implementation](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/tooling/agent-tool-provider.cpp)
- [OpenAPI tool provider implementation](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/openapi/agent-openapi-provider.cpp)
