# Architecture

llama-agent is organized as a portable runtime surrounded by host adapters.

```text
client
  |
  v
host / daemon / embedded adapter
  |-- lifecycle, credentials, authority, resources, transport
  v
common agent runtime
  |-- sessions, turns, thinking, planning, events, continuation
  |-- tool catalog, validation and execution seams
  v
llama.cpp inference
```

The system overview is grouped into families so readers can move from the
domain model to execution and then to integration surfaces:

```text
System Overview
├─ Concepts / Architecture / Principles
├─ Runtime and execution
│  ├─ Phases / Sessions / Thinking Modes / Planning
│  ├─ Context / Chunking / Continuation / Repair
│  └─ Inference and Scheduling
├─ Tools and state
│  ├─ Tools / Configuration / Model Projections
│  ├─ Bindings / Observations / Resources / Chunking
│  └─ Persistence / State Ownership / Research
└─ Integration surfaces
   ├─ Protocols / Events / MCP / Multimodal
   └─ Hosts / Sandbox
```

## Main boundaries

| Boundary | Owner | Rule |
| --- | --- | --- |
| Inference | llama.cpp/runtime driver | Model generation is bounded and observable. |
| Thinking | Common agent runtime | Reflection, deliberate planning and research share turn/session contracts. |
| Tools | Host-resolved runtime view | Capabilities and policy are resolved before model projection. |
| State | Scoped stores and host authority | Memory, plans and resources retain scope and provenance. |
| Execution | Host adapters | OS commands, credentials, network and sandboxes never become implicit model authority. |
| Protocol | Daemon/client adapters | JSONL, MCP and HTTP/SSE serialize existing semantics. |

The implementation is primarily split between `common/agent/` for portable
contracts and runtime behavior and `tools/agent/` for host-facing adapters.
