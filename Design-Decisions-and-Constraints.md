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
