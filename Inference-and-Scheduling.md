# Inference and Scheduling

Logical agent concurrency, tool execution and model inference capacity are
separate concerns. The code deliberately has seams for asynchronous work, but
the standard daemon turn is not yet a fully non-blocking actor runtime.

```mermaid
flowchart TD
    A[Transport adapters] --> B[Bounded command queue]
    B --> C[Session dispatcher and lanes]
    C --> R[Residency admission and profile pin]
    R --> D[Inference admission gate]
    D --> E[Session-owned model/context execution]
    C --> F[Tool execution]
```

The same session normally serializes turns. Different sessions can progress in
parallel when capacity exists. The inference gate independently bounds active
model work, queues named waiters and preserves priority-aware FIFO ordering
with bounded aging. Cancellation and deadlines apply to queued and active
operations through request, turn and session identity.

The inference gate governs executable generation work. Before reaching it, a
separate residency manager resolves the host-selected profile, pins a resident
model or waits for an evictable slot, then releases that pin after the complete
turn. This is not phase routing: planning, research and final answer still use
the same selected profile for a turn. The optional embedding model remains a
retrieval provider outside the generation gate. See [Model Profiles and
Catalog](Model-Profiles-and-Catalog).

## HTTP generation is a separate execution backend

An explicit HTTP profile uses the same turn-level selection/authorization model but sends
generation to a server. It currently waits synchronously for a complete response, uses
scalar batch fallback and cannot interrupt an in-flight call; the configured HTTP timeout
bounds waiting. This does not add remote GPU scheduling, local KV sharing, FlyDelta model
hooks or per-phase routing. See [HTTP inference](HTTP-Inference).

## Current async boundary

The standard agent loop remains synchronous once it has entered a tool call:
it invokes the tool runtime and waits for the result before the turn proceeds.
This is the normal behavior for daemon and CLI requests today.

There is, however, an explicit opt-in async tool contract beneath that loop.
A host-side tool view can report that a named tool supports async execution,
start an operation, poll it and request cancellation. Native tools and remote
MCP tools both implement this seam by running their ordinary bounded call in a
separate future. The operation gets a stable identity, a deadline and a
cooperative cancellation token.

```mermaid
sequenceDiagram
    participant T as Turn driver
    participant R as Tool runtime
    participant W as Tool worker/future
    T->>R: execute(tool call) - current default
    R-->>T: terminal tool result
    Note over T,R: Standard turn path is synchronous
    T->>R: begin_async(tool call) - opt-in seam
    R->>W: start bounded call
    R-->>T: operation id + deadline
    loop until ready or cancelled
        T->>R: poll_async(operation id)
        R-->>T: pending or terminal result
    end
```

That distinction matters: moving the blocking call to a future does not by
itself make the full daemon non-blocking. The current session manager can
represent a parked turn waiting for a tool or inference operation, but its
normal lane-draining loop still polls waiting work. The standard production
tool context also does not currently nominate tools for the async path. The
provider seam is therefore real and tested, but it is not the default
scheduling model yet.

## What is intentionally serialized?

One session lane owns one active turn at a time. That protects ordering of
conversation state, plan updates, memory proposals, events and cancellation.
It does not prevent distinct sessions from being admitted independently, but
inference capacity remains a separate limit; increasing dispatcher workers
does not automatically increase safe GPU/model concurrency.

Tool cancellation is cooperative. The runtime can record a cancellation
request and the adapter can pass it to the operation, but a subprocess, native
implementation or remote MCP provider must reach a cancellation/deadline check
before the work actually stops. Timeouts therefore bound the host contract and
result handling; they are not a guarantee that every external side effect can
be rolled back.

## Design gap and direction

The current boundary is useful because it establishes the hard contracts
before broad parallelism: operation identity, session ownership, deadlines,
cancellation, event order and terminal outcomes. It avoids putting those
semantics in a transport adapter or GPU backend.

The remaining work for a genuinely non-blocking design is a ready-lane queue
and wake-up mechanism, so a worker can release a lane while external I/O or an
inference operation waits. That work also needs explicit fairness, bounded
worker ownership, end-to-end cancellation behavior, and backend-aware model
slot/batching policy. Those additions must preserve the current rule that a
session's state is owned by its lane.

## Source home

- [Portable inference contract](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/agent-inference.h)
- [Inference and execution seams](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/runtime)
- [Server-context inference host](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/runtime)
- [Tool runtime async contract](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/runtime/agent-tool-runtime.h)
- [Tool provider async implementation](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/tooling/agent-tool-provider.cpp)
- [Session lanes and pending operations](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/runtime/agent-runtime-session-manager.cpp)
