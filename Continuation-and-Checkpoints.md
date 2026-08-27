# Continuation and Checkpoints

A continuation remains inside the same accepted turn and session lane:

```mermaid
flowchart LR
    A[Bounded inference slice] --> B[Limit or context-pressure boundary]
    B --> C[Compact working-state projection]
    C --> D[Resume same plan and turn]
    D --> E[Terminal result or bounded checkpoint]
```

The checkpoint carries turn and plan identity, plan revision, active step or
next action, sequence, reason and bounded resource/chunk references. A changed
plan revision cannot silently resume stale work. `max_continuations` limits
automatic slices; exhaustion returns an incomplete result rather than claiming
success.

Cancellation and deadlines are checked before the next slice. Continuation is
not a new queue item, second plan, memory record or parallel cancellation
mechanism.

## Source home

- [Continuation contract](https://github.com/peterkallden/llama/blob/master/common/agent/agent-continuation.h)
- [Working state and turn summary](https://github.com/peterkallden/llama/tree/master/common/agent)
- [Resident turn and session execution](https://github.com/peterkallden/llama/tree/master/tools/agent/runtime)
