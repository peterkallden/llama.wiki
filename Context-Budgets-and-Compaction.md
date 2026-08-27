# Context Budgets and Compaction

The host budgets the model-facing context by section: plan, steps, tool
observations, input resources, memory, overlays, chunks and working state.
`context_size` is the model token context; character budgets are conservative
rendering limits and are not tokenizer-precise.

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Compact_recommended
    Compact_recommended --> Compact_required
    Compact_required --> Continuation_required
```

Current compaction is bounded projection, not a general conversation-history
store. It can compact model-facing observations, memory/policy overlays and
continuation working state while canonical plans, observations, resources and
bindings remain unchanged. Context pressure can therefore create a checkpoint
without rewriting the source of truth.

## What compaction does and does not do

Compaction chooses a smaller, typed view for the next model call: it can retain
the active objective, completed observations, selected memory/policy guidance
and necessary resource references while omitting repeated or oversized detail.
It does not delete the canonical plan, alter a stored resource or silently
change a binding. The host can always reconstruct the authoritative state from
its normal stores and contracts.

When the remaining budget is too small, the runtime creates a continuation
checkpoint or returns an incomplete bounded result. It must not pretend that a
truncated context produced a complete answer.

## Source home

- [Context budgets](https://github.com/peterkallden/llama/blob/master/common/agent/agent-context-budgets.h)
- [Context pressure and compaction contracts](https://github.com/peterkallden/llama/tree/master/common/agent)
- [Memory overlays and policy packs](https://github.com/peterkallden/llama/tree/master/common/memory)
