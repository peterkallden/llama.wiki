# Context Budgets and Compaction

The host budgets the model-facing context by section: plan, steps, tool
observations, input resources, memory, overlays, chunks and working state.
`context_size` is the requested model token context. Omitted/zero selects automatic
llama.cpp fitting; a nonzero value requests an explicit size. The resident backend
reports fitted per-slot capacity, which may differ from a nominal model context.
Character budgets remain rendering controls; selected optional sections now use
adaptive allocation against that effective capacity.

## Fitted capacity and phase projections

Planning, reasoning and memory learning reserve mandatory instructions, current request,
output and template headroom first. Optional memory/overlay demand shares the remainder.
Planning also shares that space with resource/dataset inventory and project graph context.
Configured character targets become soft allocation weights; unused capacity can move
to another section. Omitted targets follow observed demand. Resource-chunk, checkpoint,
transport and result ceilings remain hard limits.

Inventories retain whole descriptors and disclose omitted entries. Current-turn required
attachments are retained even beyond a soft target so final admission can report that
mandatory context does not fit. Graph projections shrink at node/edge boundaries or are
omitted with explicit status. The allocator uses the resident tokenizer when available;
the backend still tokenizes the complete rendered prompt before inference. The CLI's
per-generation context uses explicit size or model training-context metadata for admission;
automatic admission there does not guarantee memory allocation will fit.

Final synthesis receives the task frame and bounded verified observations rather than
the full A* route/procedures. Reflection receives relevant step/contracts/evidence and
draft rather than the entire tool catalog. Canonical results remain available for typed
bindings and host verification even when their model-facing projection is smaller.
See [Host verification and repair](Host-Verification-and-Repair).

Synthesis and reflection now share mandatory host completion context. Review must fit
the complete draft and its synthesis context plus output reserve; a prefix cannot stand
in for unseen answer text. Optional observation allocation scales around these obligations,
without the former fixed per-observation 900-character ceiling. An output-limited draft
needs bounded concise regeneration, not acceptance of an incomplete response.

HTTP profiles require explicit capacity and use conservative remote token estimates.
Text chunk sizing also derives from active capacity, with explicit byte settings acting
as ceilings; see [HTTP inference](HTTP-Inference) and [Chunking](Chunking-and-Resource-Processing).
Private unapproved draft/review display records do not become accepted compaction history.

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
Where tokenizer/fitted capacity is available, compaction also includes the current
request and output reservation. Graph retrieval uses the current request first and
omits history from its search query under pressure. This reduces optional retrieval
cost without bypassing protected instruction or checkpoint coverage rules.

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

- [Shared capacity allocator](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/agent-context-allocation.cpp)

- [Conversation-context design and controls](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-runtime.md)
- [Session context store](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/runtime/agent-session-context-store.cpp)
- [Host compaction and generation integration](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/runtime/agent-runtime-session-host.cpp)
- [Context budgets](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/agent-context-budgets.h)
- [Context pressure and compaction contracts](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent)
- [Memory overlays and policy packs](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/memory)
