# System Overview

This is the conceptual entry point for how llama-agent is shaped.

```text
System Overview
├─ Concepts
├─ Architecture
├─ Principles
├─ Runtime
├─ Runtime Phases and Drivers
├─ Context Budgets and Compaction
├─ Continuation and Checkpoints
├─ Structured Generation and Repair
├─ Tools and Capabilities
├─ Compact Contracts and Model Projections
├─ State and Resources
├─ Chunking and Resource Processing
├─ State Ownership and Lifetimes
├─ Research and Evidence
├─ Daemon and Protocols
└─ Platforms and Clients
```

- [Concepts](Concepts) — shared vocabulary.
- [Architecture](Architecture) — components and ownership boundaries.
- [Principles](Principles) — rules for extending the system.
- [Runtime](Runtime) — turn execution and thinking modes.
- [Runtime Phases and Drivers](Runtime-Phases-and-Drivers)
- [Sessions and Turns](Sessions-and-Turns) — lifetime, cancellation and continuation.
- [Thinking Modes](Thinking-Modes) — reflective, deliberate and research flows.
- [Planning](Planning) — workflows, blueprints, procedures, plans and observations.
- [Context Budgets and Compaction](Context-Budgets-and-Compaction)
- [Continuation and Checkpoints](Continuation-and-Checkpoints)
- [Structured Generation and Repair](Structured-Generation-and-Repair)
- [Tools and Capabilities](Tools-and-Capabilities)
- [Compact Contracts and Model Projections](Compact-Contracts-and-Model-Projections)
- [Tool Catalog and Navigation](Tool-Catalog-and-Navigation)
- [Typed Bindings and Observations](Typed-Bindings-and-Observations)
- [Resources and Artifacts](Resources-and-Artifacts)
- [Chunking and Resource Processing](Chunking-and-Resource-Processing)
- [State Ownership and Lifetimes](State-Ownership-and-Lifetimes)
- [Research and Evidence](Research-and-Evidence)
- [Persistence](Persistence)
- [Inference and Scheduling](Inference-and-Scheduling)
- [Protocols and Events](Protocols-and-Events)
- [Daemon and Protocols](Daemon-and-Protocols)
- [MCP](MCP)
- [Multimodal](Multimodal)
- [Sandbox and Execution](Sandbox-and-Execution)
- [Hosts and Clients](Platforms-and-Clients)

The detailed architecture reference is [`docs/agent/agent-runtime.md`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-runtime.md).
