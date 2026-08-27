# Configuration Lifecycle and Reload

`llama-agent` treats host configuration as an immutable runtime snapshot. This
is a deliberate operational and security choice: a turn must not start under
one model, store, listener or tool policy and silently continue under another.

```mermaid
flowchart LR
    A["Configuration file"] --> B["Validate complete candidate"]
    B --> C{"Requires restart?"}
    C -->|"Yes"| D["Reject reload and return field paths"]
    C -->|"No"| E["Publish new immutable snapshot"]
    E --> F["New operations use snapshot"]
    G["Existing turn or provider client"] --> H["Keeps its materialized state"]
```

Reload is therefore not a live-edit mechanism for every setting. It is a
bounded, all-or-nothing configuration transition for future work.

## Why snapshots are used

The daemon has concurrent concerns: session lanes, queued work, active model
contexts, store handles, MCP provider clients and HTTP/MCP adapters. Mutating
their shared options object in place would make it difficult to explain which
policy an active operation observed.

A snapshot gives each request and resolved tool view a stable configuration for
its lifetime. This supports reproducible diagnostics, prevents an authority
change halfway through a turn, and makes reload failure explicit rather than
partially applying a risky configuration.

## Changes that require a restart

The current implementation rejects a reload when it changes resources that are
already assembled into the resident daemon. Important groups are:

| Group | Examples | Why a restart is required |
| --- | --- | --- |
| Models and inference | Primary model, embedding model, GPU layers, runtime default mode, generation/thread settings and inference capacity. | Loaded model/context and admission state cannot be safely replaced beneath active sessions. |
| Durable stores | Memory, plan, data and resource metadata/blob backends or paths. | Store handles, data ownership and migration/backup semantics must remain coherent. |
| Runtime policy | Thinking mode, planning/learning settings, continuation/research/reflection limits and queue/worker sizing. | Existing lanes and runtime assembly were created from those values. |
| Tool authority | Active tool profile, capability map and configured profile definitions. | A resolved tool view is intentionally immutable for the running instance. |
| Listeners | Inbound MCP enablement, bind address, port, path and allowed origin. | Listener lifetime is owned by the service host, not by a reload request. |

If any restart-required field differs, the candidate is not partially applied.
The response identifies the affected field paths so an operator can perform a
controlled restart.

## What can change for new operations

Reload has a deliberately smaller mutable surface. The code can publish
changes such as a canonical repository root, provider additions/removals or
replacements by stable provider ID, selected inbound-MCP authorization policy,
and bounded turn-timeout settings. The exact applied-field list is returned by
the reload result and should be treated as authoritative for the running
version.

Provider reload does not rebuild an already-running provider client or rewrite
the tool view materialized for an active turn. For inbound MCP HTTP, the
provider catalog can be replaced atomically for new requests. This gives new
work a consistent view without pretending that an in-flight operation was
migrated.

## Operational sequence

1. Prepare and validate the complete replacement configuration outside the
   running daemon where possible.
2. Use local JSONL administration to request `reload_config`.
3. Inspect `applied_fields`, `restart_required`, provider changes and any
   warning in the response.
4. If restart is required, drain work, preserve durable state and restart
   through the selected supervisor/container lifecycle.
5. Verify readiness, resolved tools/providers and the intended caller policy
   before routing new work.

Reload is local administration, not a remote policy-control surface. It must
be protected like other daemon administration commands.

## Consequences for architecture

This decision is the counterpart to host-owned authority: policies are
resolved before model projection and remain inspectable while a turn runs. It
also explains why model routing, listener changes and backend changes belong
to a new host/runtime instance rather than to an agent tool call.

Related pages: [Configuration and Capabilities](Configuration-and-Capabilities),
[Runtime State and Model Lifetimes](Runtime-State-and-Model-Lifetimes),
[Deployment](Deployment), [Daemon and Protocols](Daemon-and-Protocols), and
[Security Model](Security-Model).

## Source home

- [Daemon reload classification and snapshot publishing](https://github.com/peterkallden/llama/blob/master/tools/agent/daemon/agent-daemon-main.cpp)
- [Reload command/result lifecycle](https://github.com/peterkallden/llama/blob/master/tools/agent/daemon/agent-daemon-service.cpp)
- [JSONL reload protocol result](https://github.com/peterkallden/llama/blob/master/tools/agent/daemon/agent-daemon-protocol.cpp)
- [Detailed runtime design notes](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-runtime.md)
