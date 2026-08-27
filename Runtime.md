# Runtime and thinking

An agent turn is host-scoped and bounded. The runtime selects a thinking mode,
prepares inference, validates structured output, executes approved actions and
emits typed events. Supported modes include ordinary chat, reflective,
deliberate and research-oriented flows.

Reflection and regeneration are bounded. Context pressure can produce a
host-owned continuation checkpoint; continuation re-enters the same driver
with bounded working state rather than creating an unbounded background loop.

## What happens during a turn?

```mermaid
flowchart LR
    A[Accepted request] --> B[Bind session and scope]
    B --> C[Resolve thinking mode]
    C --> D[Prepare bounded context]
    D --> E[Infer, plan and call approved tools]
    E --> F[Review or research when selected]
    F --> G{Within budget and complete?}
    G -- yes --> H[Terminal result]
    G -- no, resumable --> I[Continuation checkpoint]
    G -- no, terminal --> J[Typed failure or incomplete result]
```

The runtime owns this flow once the host has admitted a turn. It keeps plan,
resource, cancellation and event identities together, so a reflection phase or
continuation cannot become a second untracked operation.

## What does the runtime not own?

It does not select credentials, expose a network listener, discover host files
or grant a tool capability. Those are host responsibilities supplied through
resolved contracts. This is why the same runtime can run behind a CLI, daemon,
Android service or future embedded host without changing its core semantics.

## Source home

- [Portable runtime contract](https://github.com/peterkallden/llama/blob/master/common/agent/agent-runtime.h)
- [Runtime seams](https://github.com/peterkallden/llama/tree/master/common/agent/runtime)
- [Host/runtime assembly](https://github.com/peterkallden/llama/tree/master/tools/agent/runtime)

See [Agent Runtime Architecture](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-runtime.md) for event order,
budgets, resource lineage and migration notes.
