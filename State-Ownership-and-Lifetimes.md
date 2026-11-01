# State Ownership and Lifetimes

Every state object has one owner and one source of truth. Other layers keep
identifiers, references or bounded projections.

| State class | Examples | Cleanup boundary |
| --- | --- | --- |
| Durable domain | Memory, plan, resource, project graph, research draft/revision, case and document revision | Store and scope policy |
| Resident runtime | Session lane, pending operation | Session close, terminal operation or process exit |
| Turn workspace | Active controller scratch state and provisional work | Turn terminal; explicitly saved drafts survive |
| Event projection | Event history and subscriptions | Bounded retention or unsubscribe |

Keep these identities separate: namespace, project, session, turn and
operation. Events describe transitions but are not authoritative session,
plan, memory or resource state.

Scope and lifetime answer different questions. Namespace/project/session/turn
identify the authority and context in which state is valid; the owner and
cleanup boundary decide when it disappears. For example, closing a resident
session lane removes its live state but does not remove project-scoped plans or
memory. The supported scope matrix, including the distinction between global
within a namespace and cross-tenant state, is documented in
[Sessions and Turns](Sessions-and-Turns).

## Saved and transient views

Research has project/session identity with chat-owned drafts; case/document publication
uses immutable revisions and expected-head checks. A browser draft or event projection
is not a published head. FlyDelta additionally separates queue ownership, phase checkpoint,
execution ledger and worker-commit acknowledgement. See [Research and evidence](Research-and-Evidence),
[Project context graph](Project-Context-Graph), [Documents, reports and visualizations](Documents-Reports-and-Visualizations)
and [FlyDelta](FlyDelta-Sideband-Learning).

## Source home

- [Scope, runtime context and working-state contracts](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent)
- [Session host and resident runtime](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/runtime)
- [Daemon service and operation state](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/daemon)
