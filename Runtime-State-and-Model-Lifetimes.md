# Runtime State and Model Lifetimes

The agent does not treat “the model” as one undifferentiated object. It keeps
loaded-model state, active inference context, resident session state and
turn/operation state separate because they have different owners, reuse rules
and safe cleanup boundaries.

```mermaid
flowchart TB
    H["Host configuration"] --> R["Process-wide residency manager"]
    R --> M["Pinned loaded profile/model state"]
    M --> I["Session-owned inference context"]
    N["Namespace + session"] --> S["Resident session lane"]
    S --> T["Turn"]
    T --> O["Tool or inference operation"]
    I --> T
    T --> P["Plan, memory and resources by scope"]
```

The arrows describe dependencies, not ownership transfer. The host owns model
and backend configuration; the session lane owns conversational ordering; a
turn owns its bounded work; durable stores own memory, plans and resources.

## The four lifetime layers

| Layer | Identity and owner | Reused for | Ends or changes when |
| --- | --- | --- | --- |
| **Loaded model/profile** | Process-wide residency manager; host-selected load key: base, backend, projector, load settings and active overlays. | Compatible sessions and turns while the profile is resident. | LRU eviction after unpinning, model/backend identity changes or host stop. |
| **Inference context** | Session host, keyed by profile/cache identity. | Inference within one compatible session/profile. | Profile/context identity changes, session reset or resident runtime stop. |
| **Session lane** | Namespace plus session ID, with an optional project association. | Ordered conversation state and sequential turn ownership. | Reset, close, eviction or process exit. |
| **Turn and operation** | Request/turn/operation IDs, cancellation and deadline. | Nothing beyond the bounded unit; a continuation is tied back to the same identity. | Terminal result, cancellation, timeout or bounded checkpoint continuation. |

`n_predict` and similar request-shaped settings belong to a turn. They should
not force a model reload merely because one request needs a shorter answer.
Conversely, replacing the model, its media projector or its backend is a host
lifecycle event, not an ordinary per-turn option.

## Why this split matters

Without the split, changing a turn budget could accidentally reload a model,
or closing a session could accidentally discard shared durable state. Keeping
the layers distinct provides:

- model reuse without confusing it with conversation reuse;
- a stable inference/cancellation boundary for an active turn;
- session ordering independent of model loading;
- explicit cleanup and retry behavior for pending operations;
- clear ownership when configuration reload or deployment restart occurs.

The residency manager pins a selected profile for the complete turn, then the
existing inference gate admits execution. These are separate limits: residency
decides which profiles can remain loaded; inference admission decides which
queued turn can execute now. Model loading/file I/O happens outside the global
scheduler lock, and all-pinned residency returns a visible capacity outcome.

The `server-context` backend still has a coarser concrete boundary between
loaded model and inference context than the ideal architecture, and it does
not support adapter overlays. Further backend refinement remains future work,
rather than a promise of hot model/context replacement.

## Relation to model roles and scope

This lifetime model applies to the primary generative inference path. The
optional embedding model is a separate retrieval provider; it does not become
the session's planner or response model. An MCP-delegated agent owns its own
model/session lifetimes on its own host.

Namespace, project, session and turn meanwhile describe authority and work
context. They do not by themselves decide model reuse or store deletion. See
[Sessions and Turns](Sessions-and-Turns) for the scope map, and
[Model Roles and Topology](Model-Roles-and-Topology) for the current
single-primary-model decision.

## Operator implications

- Keep model/backend changes in a controlled restart or new deployment.
- Tune turn budgets and cancellation without assuming they change loaded-model
  identity.
- Size inference capacity separately from the number of session lanes.
- Treat a session reset as resident-state cleanup, not deletion of project
  memory, plans or resources.
- Use [Configuration Lifecycle and Reload](Configuration-Lifecycle-and-Reload)
  to determine whether a proposed change is safe to apply to new operations.

## Source home

- [Runtime session state and reuse keys](https://github.com/peterkallden/llama/blob/master/tools/agent/runtime/agent-runtime-session.cpp)
- [Loaded-model and inference-context contracts](https://github.com/peterkallden/llama/blob/master/tools/agent/runtime/agent-runtime-session.h)
- [Server-context host lifecycle](https://github.com/peterkallden/llama/blob/master/tools/agent/runtime/agent-server-context-host.cpp)
- [Session lane ownership](https://github.com/peterkallden/llama/blob/master/tools/agent/runtime/agent-runtime-session-manager.h)
