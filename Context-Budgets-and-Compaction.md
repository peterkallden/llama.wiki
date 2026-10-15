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

Conversation compaction now has a session-host implementation in addition to
the existing plan, observation and memory-overlay projections. Accepted user
turns, completed assistant turns and immutable checkpoint revisions are stored
as scoped resource records. A persistent resource backend permits restoration
after a daemon restart; an in-memory backend is transient.

## Conversation history and checkpoint flow

```mermaid
flowchart TD
    A[Immutable conversation turn records] --> B[Compose instructions, checkpoint, recent turns and evidence refs]
    B --> C{History pressure or uncovered source turns?}
    C -->|yes| D[One bounded tool-free summary generation]
    D --> E[Validate exact source-handle coverage]
    E -->|accepted| F[Persist new checkpoint revision]
    E -->|rejected| G[Keep previous checkpoint]
    C -->|no| H[Normal model call]
    F --> H
    G --> I[Recompose or fail before generation if history cannot fit]
```

The summarizer receives short handles such as `S1` and `S2`. The host checks
coverage and binds them back to immutable source turns. A generated summary
is orientation; exact user instructions retain their original authority.
Pressure is measured on the rendered projection and framing, including the
current request. Uncovered history cannot simply disappear to make a prompt fit.

Internal `agent.context.*` resources are excluded from ordinary model-visible
resource candidates. Reset starts a new conversation epoch and retains old
durable records. Session history is separate from reusable long-term memory.

## Configuration quick guide

The defaults are:

```json
{
  "runtime": {
    "context_management": {
      "enabled": true,
      "persist_session": true,
      "semantic_compaction": true,
      "recent_turns": 2,
      "summary_max_tokens": 512,
      "max_summary_calls_per_turn": 1,
      "max_history_chars": 32768
    }
  }
}
```

`max_history_chars` is a rendering budget, not a token count.
`semantic_compaction: false` or `max_summary_calls_per_turn: 0` keeps history
recording and deterministic composition but disables model-generated summaries.
`enabled: false` disables the conversation-context subsystem. Neither setting
disables plan working-state compaction or resource chunking. Persistence also
requires persistent blob and metadata backends.

See the checked-in [context configuration example](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/examples/agent-context-management.json)
and [disabled configuration](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/examples/agent-context-management-disabled.json).

## What compaction does and does not do

Plan and overlay compaction choose a smaller, typed view for the next model call: they retain
the active objective, completed observations, selected memory/policy guidance
and necessary resource references while omitting repeated or oversized detail.
These projections do not delete the canonical plan, alter a stored resource or silently
change a binding. The host can always reconstruct the authoritative state from
its normal stores and contracts.

When the remaining budget is too small, the runtime creates a continuation
checkpoint or returns an incomplete bounded result. It must not pretend that a
truncated context produced a complete answer.

Set `LLAMA_AGENT_RESIDENT_TRACE=1` to inspect compaction counts, coverage,
accepted/rejected proposals and estimated prompt size. Exact prompt/output
content additionally requires `LLAMA_AGENT_CONTEXT_TRACE_CONTENT=1`; it may
contain user data. These traces distinguish a valid checkpoint from a summary
that merely generated successfully.

## Source home

- [Conversation-context design and controls](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-runtime.md)
- [Session context store](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/runtime/agent-session-context-store.cpp)
- [Host compaction and generation integration](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/runtime/agent-runtime-session-host.cpp)
- [Context budgets](https://github.com/peterkallden/llama/blob/master/common/agent/agent-context-budgets.h)
- [Context pressure and compaction contracts](https://github.com/peterkallden/llama/tree/master/common/agent)
- [Memory overlays and policy packs](https://github.com/peterkallden/llama/tree/master/common/memory)
