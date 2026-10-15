# Runtime Phases and Drivers

The runtime separates orchestration from mode-specific work. The turn driver
owns the bounded operation and its lifecycle; host assembly supplies inference,
stores, tools, policy and execution control; thinking phases implement the
mode-specific reflection or research behavior.

```mermaid
flowchart LR
    A[Accepted turn] --> B[Mode resolution]
    B --> C[Plan and context preparation]
    C --> D[Inference and tool execution]
    D --> E[Reflection or research phase]
    E --> F[Answer review]
    F --> G[Terminal result or continuation checkpoint]
```

Phases share one turn, session lane, cancellation identity and event model.
They must not create parallel runtimes, queues or persistence models.

The driver now tracks `frame`, `execute`, `reflect` and `explore` as cognitive
activities inside the resolved thinking policy. Host-authorized workflow
transitions and chunk continuations keep completed observations in the same
plan. Session-host conversation composition/compaction runs around generation
and uses scoped turn/checkpoint resources, separately from plan continuation.
See [Thinking modes](Thinking-Modes), [Workflow orchestration](Workflow-Orchestration)
and [Context budgets and compaction](Context-Budgets-and-Compaction).

## Source home

- [Thinking phases](https://github.com/peterkallden/llama/tree/master/common/agent/thinking)
- [Reflection and research phase implementations](https://github.com/peterkallden/llama/tree/master/common/agent/thinking/phases)
- [Turn drivers and host assembly](https://github.com/peterkallden/llama/tree/master/tools/agent/runtime)
