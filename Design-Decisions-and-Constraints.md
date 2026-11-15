# Design Decisions and Constraints

This page is the short architectural constitution. Detailed rationale and
historical migration notes remain in the code repository's `docs/agent`.

- **Model chooses semantics; host owns deterministic mechanics.**
- **Share semantics, separate mechanics.** Hosts and clients adapt one runtime.
- **Capabilities, not platform conditionals.** Optional behavior is resolved by
  host configuration and capability checks.
- **Resources, not filesystem paths.** Cross-platform inputs use resource
  references, scope and bounded reads.
- **Tools are host-authorized.** A model-visible schema never grants authority.
- **Fail closed.** Missing required policy, backend or credential is an error.
- **Transport is not semantics.** JSONL, MCP and HTTP/SSE carry existing
  commands, results and events.
- **Persistence backend is not the domain model.** Cozo and SQLite implement
  storage seams; memory, plans and resources retain their own contracts.
- **One state object has one owner and one source of truth.** Other layers keep
  IDs, references or bounded projections.

## Recent decisions made concrete

Semantic source selection belongs to the model using registered descriptions and current
user requests. Host registration/identity checks constrain that choice; topic dictionaries
or provider-name keyword shortcuts must not substitute for it. This is an architectural
rule, with legacy embeddings still requiring their own behavior review.

Completion is multidimensional: stored artifact, finished scheduled work, sufficient
evidence and accepted answer are separate. [Synthesis and review](Synthesis-and-Review)
retains these facts without adding a second research/evidence controller.

A later turn can reuse [prior-work evidence](Continuation-and-Checkpoints) through a
validated transient view while current permissions, budgets and source freshness are
checked again. This avoids duplicating execution journals or treating historical approval
as approval of new text. [Development methods](Development-Methods) remain JSON definitions
over the ordinary planner, not hard-coded domain schedulers.

[Remote inference](HTTP-Inference) changes the generation transport and disclosure boundary,
while local tools, scope and policy remain with the host. It does not imply phase routing,
remote embeddings or distributed agent state.
