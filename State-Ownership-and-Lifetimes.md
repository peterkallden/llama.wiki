# State Ownership and Lifetimes

Every state object has one owner and one source of truth. Other layers keep
identifiers, references or bounded projections.

| State class | Examples | Cleanup boundary |
| --- | --- | --- |
| Durable domain | Memory, plan, resource | Store and scope policy |
| Resident runtime | Session lane, pending operation | Session close, terminal operation or process exit |
| Turn workspace | Research workspace, provisional work | Turn terminal |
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

## Source home

- [Scope, runtime context and working-state contracts](https://github.com/peterkallden/llama/tree/master/common/agent)
- [Session host and resident runtime](https://github.com/peterkallden/llama/tree/master/tools/agent/runtime)
- [Daemon service and operation state](https://github.com/peterkallden/llama/tree/master/tools/agent/daemon)
