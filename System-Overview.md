# System Overview

This is the conceptual entry point for how `llama-agent` works. The project is
an agent runtime: an application or daemon hosts it, gives it an explicitly
bounded set of capabilities, and receives events plus a terminal result.

## The system in one flow

```mermaid
flowchart LR
    A[Client or host] --> B[Daemon or embedded adapter]
    B --> C[Resolved policy, scope and tools]
    C --> D[Agent runtime]
    D --> E[Planning, thinking and validated tools]
    E --> F[llama.cpp inference]
    E --> G[Scoped stores, resources and sandbox]
    D --> H[Events and terminal result]
    H --> A
```

The host owns lifecycle, credentials, transport, resource authority and the
effective tool view. The common runtime owns turns, thinking phases, planning,
continuation, events and the meaning of tool results. This distinction is the
key to the whole architecture: model output can propose an action, but only the
resolved host policy can authorize it.

## How to use this section

Read the pages in the order that matches your question:

- **What is a turn and how does it progress?** Start with Runtime, Sessions and
  Turns, Thinking Modes and Planning.
- **How does the runtime stay bounded?** Read Context Budgets, Continuation,
  Structured Generation and Inference.
- **What can the model see or do?** Read Tools, Configuration, Model
  Projections, Bindings and Resources.
- **Where does state live?** Read Persistence, State Ownership and Research.
- **How does an application connect?** Read Daemon and Protocols, JSONL,
  HTTP/SSE, MCP, Platforms and Sandbox.

```mermaid
flowchart TD
    A[System overview] --> B[Foundations]
    A --> C[Runtime and bounded work]
    A --> D[Tools, resources and durable state]
    A --> E[Integration and deployment]
    B --> B1[Concepts, architecture and principles]
    C --> C1[Runtime phases, sessions, thinking and planning]
    C --> C2[Budgets, continuation, repair and failure recovery]
    D --> D1[Capabilities, model projections and bindings]
    D --> D2[Resources, chunking, research and learning]
    D --> D3[Persistence, packages and schema evolution]
    E --> E1[Daemon, protocols, delivery and event flow]
    E --> E2[MCP, OpenAPI, multimodal, sandbox and platforms]
```

- [Concepts](Concepts) — shared vocabulary.
- [Architecture](Architecture) — components and ownership boundaries.
- [Model Roles and Topology](Model-Roles-and-Topology) — primary generation,
  optional embeddings, multimodal components and delegated agent boundaries.
- [Model Profiles and Catalog](Model-Profiles-and-Catalog) — named model
  identity and cache rules for a future routing capability.
- [Runtime State and Model Lifetimes](Runtime-State-and-Model-Lifetimes) —
  model, inference context, session and turn ownership.
- [Principles](Principles) — rules for extending the system.
- [Runtime](Runtime) — turn execution and thinking modes.
- [Runtime Phases and Drivers](Runtime-Phases-and-Drivers)
- [Sessions and Turns](Sessions-and-Turns) — lifetime, cancellation and continuation.
- [Thinking Modes](Thinking-Modes) — reflective, deliberate and research flows.
- [Planning](Planning) — workflows, blueprints, procedures, plans and observations.
- [Workflow Orchestration](Workflow-Orchestration) — capability envelopes, bounded graphs and continuations.
- [Development Methods](Development-Methods) — dependency-ordered phases and bounded planner/review slices.
- [HTTP Inference](HTTP-Inference) — explicit remote generation with local agent authority and services.
- [Synthesis and Review](Synthesis-and-Review) — completion, partial evidence, blockers and unverified draft delivery.
- [Host Verification and Repair](Host-Verification-and-Repair) — result requirements, evidence handles and bounded review.
- [Project Context Graph](Project-Context-Graph) — scoped proposals and source follow-up.
- [Source Code Analysis](Source-Code-Analysis) — semantic navigation and source-bound development receipts.
- [Investigation Workspace](Investigation-Workspace) — revisioned mixed-source cases and analyst review.
- [Documents, Reports and Visualizations](Documents-Reports-and-Visualizations) — frozen evidence, editing and publication.
- [Historical Outcome Guidance](Outcome-Guidance) — shared statistical math with domain-owned search authority.
- [Model-facing DSL](Model-Facing-DSL) — flat tool/plan proposals and schema-aware normalization.
- [SemiOracle](SemiOracle) — bounded rule verification, state transitions and learning evidence.
- [Context Budgets and Compaction](Context-Budgets-and-Compaction)
- [Continuation and Checkpoints](Continuation-and-Checkpoints)
- [Structured Generation and Repair](Structured-Generation-and-Repair)
- [Failure Model and Recovery](Failure-Model-and-Recovery)
- [Tools and Capabilities](Tools-and-Capabilities)
- [Tool Reference](Tool-Reference) — complete built-in inventory, inputs, results and availability requirements.
- [Compact Contracts and Model Projections](Compact-Contracts-and-Model-Projections)
- [Tool Catalog and Navigation](Tool-Catalog-and-Navigation)
- [Typed Bindings and Observations](Typed-Bindings-and-Observations)
- [Resources and Artifacts](Resources-and-Artifacts)
- [Chunking and Resource Processing](Chunking-and-Resource-Processing)
- [State Ownership and Lifetimes](State-Ownership-and-Lifetimes)
- [Research and Evidence](Research-and-Evidence)
- [Persistence](Persistence)
- [Schema Evolution and Migrations](Schema-Evolution-and-Migrations)
- [Learning and Behavioral Reuse](Learning-and-Behavioral-Reuse)
- [Model Adaptation](Model-Adaptation)
- [Training Model Adapters](Training-Model-Adapters)
- [Agent Packages and Bootstrap](Agent-Packages-and-Bootstrap)
- [Inference and Scheduling](Inference-and-Scheduling)
- [Runtime State and Model Lifetimes](Runtime-State-and-Model-Lifetimes)
- [Protocols and Events](Protocols-and-Events)
- [Daemon and Protocols](Daemon-and-Protocols)
- [Configuration Lifecycle and Reload](Configuration-Lifecycle-and-Reload)
- [OpenAPI Providers](OpenAPI-Providers)
- [JSONL Protocol and Daemon API](JSONL-Protocol-and-Daemon-API)
- [Request Delivery and Retries](Request-Delivery-and-Retries)
- [Event Delivery and Backpressure](Event-Delivery-and-Backpressure)
- [MCP](MCP)
- [Multimodal](Multimodal)
- [Sandbox and Execution](Sandbox-and-Execution)
- [Hosts and Clients](Platforms-and-Clients)
- [Web Client](Web-Client) — example application views, user flows and daemon integration.
- [Tokenwise Recirculation](Tokenwise-Recirculation) — isolated experimental same-token replay, KV dependencies and measurement limits.

The detailed architecture reference is [`docs/agent/agent-runtime.md`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-runtime.md).
