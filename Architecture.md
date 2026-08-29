# Architecture

llama-agent is organized as a portable runtime surrounded by host adapters.

```mermaid
flowchart TD
    A[Client] --> B[Host, daemon or embedded adapter]
    B --- B1[Lifecycle, credentials, authority, resources and transport]
    B --> C[Common agent runtime]
    C --- C1[Sessions, turns, thinking, planning, events and continuation]
    C --- C2[Tool catalog, validation and execution seams]
    C --> D[llama.cpp inference]
```

The system overview is grouped into families so readers can move from the
domain model to execution and then to integration surfaces:

```mermaid
flowchart TD
    A[System overview] --> B[Concepts, architecture and principles]
    A --> C[Runtime and execution]
    A --> D[Tools and state]
    A --> E[Integration surfaces]
    C --> C1[Phases, sessions, modes and planning]
    C --> C2[Context, chunking, continuation and repair]
    C --> C3[Inference and scheduling]
    D --> D1[Tools, configuration and model projections]
    D --> D2[Bindings, observations, resources and chunking]
    D --> D3[Persistence, state ownership and research]
    E --> E1[Protocols, events, MCP and multimodal]
    E --> E2[Hosts and sandbox]
```

## Main boundaries

| Boundary | Owner | Rule |
| --- | --- | --- |
| Inference | llama.cpp/runtime driver | Model generation is bounded and observable. |
| Thinking | Common agent runtime | Reflection, deliberate planning and research share turn/session contracts. |
| Model roles | Host/runtime inference assembly | One host-selected generation profile serves all runtime phases for a turn; bounded multi-model residency may keep several profiles loaded. An optional embedding model serves retrieval. External MCP agents are delegated runtimes, not internal model phases. |
| Tools | Host-resolved runtime view | Capabilities and policy are resolved before model projection. |
| State | Scoped stores and host authority | Memory, plans and resources retain scope and provenance. |
| Execution | Host adapters | OS commands, credentials, network and sandboxes never become implicit model authority. |
| Protocol | Daemon/client adapters | JSONL, MCP and HTTP/SSE serialize existing semantics. |

The implementation is primarily split between `common/agent/` for portable
contracts and runtime behavior and `tools/agent/` for host-facing adapters.
The detailed ownership seams — including where dataset references, provider
adapters, projections and materialization helpers belong — are captured in the
[runtime seams and ownership guide](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-runtime-seams.md).
The model-role boundary and the current non-goal of phase-specific or
distributed model routing are described in [Model Roles and Topology](Model-Roles-and-Topology).
The complementary ownership split between model, inference context, session and
turn is documented in [Runtime State and Model Lifetimes](Runtime-State-and-Model-Lifetimes).

## How one request becomes work

```mermaid
sequenceDiagram
    participant C as Client or host
    participant H as Host adapter
    participant R as Common runtime
    participant T as Authorized tool boundary
    participant I as llama.cpp / store / sandbox

    C->>H: request, resources and optional limits
    H->>H: authenticate and resolve scope/policy
    H->>R: bound turn request + effective tool view
    R->>R: select mode, plan and prepare context
    R->>I: bounded inference
    R->>T: validated tool proposal, if needed
    T->>I: approved operation
    I-->>R: typed result or failure
    R-->>H: events + terminal result
    H-->>C: transport-specific response
```

The host adapter may change how requests arrive—for example JSONL, HTTP/SSE,
MCP, CLI or Android/JNI—but it must not create a different definition of a
turn, plan, tool result or authority. Conversely, the common runtime must not
discover credentials, bind sockets or choose an operating-system sandbox.

## What this separation prevents

It prevents transport-specific agent behavior, tool authorization based on
model text, and a second persistence or scheduling model in a client adapter.
When a new platform is added, it should supply host services to the existing
runtime rather than reimplement planning, memory or lifecycle semantics.
