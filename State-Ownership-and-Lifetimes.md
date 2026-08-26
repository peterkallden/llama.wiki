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
