# Context Budgets and Compaction

The host budgets the model-facing context by section: plan, steps, tool
observations, input resources, memory, overlays, chunks and working state.
`context_size` is the model token context; character budgets are conservative
rendering limits and are not tokenizer-precise.

```text
normal
  -> compact_recommended
  -> compact_required
  -> continuation_required
```

Current compaction is bounded projection, not a general conversation-history
store. It can compact model-facing observations, memory/policy overlays and
continuation working state while canonical plans, observations, resources and
bindings remain unchanged. Context pressure can therefore create a checkpoint
without rewriting the source of truth.
