# Sessions and Turns

The session host now records conversation turns and immutable compaction
checkpoints through scoped resources. Durable restoration requires persistent
resource backends. Reset begins a new epoch rather than deleting older
records. This history is separate from a plan's working-state checkpoint and
from reusable memory. See [Context budgets and compaction](Context-Budgets-and-Compaction).

```mermaid
flowchart TD
    A[Namespace and project] --> B[Session]
    B --> C[Turn 1]
    B --> D[Turn 2]
    B --> E[Turn 3]
```

A session is a live runtime and conversation lane. A turn is one bounded unit
of work:

```mermaid
flowchart LR
    A[Text and resources] --> B[Runtime reasoning and approved tools]
    B --> C[Response, artifacts and events]
```

The host owns session lifetime and identity. The lane driver owns active-turn
and pending-operation state; one session normally serializes its turns while
different sessions may progress independently when inference capacity exists.

Cancellation, deadlines, reset and close are lifecycle operations, not special
transport behavior. A continuation checkpoint resumes the same turn with
bounded working state, plan/resource provenance and the original cancellation
identity. It is not a second plan or a memory record.

The longer-lived identities are intentionally distinct: namespace is an
authority boundary, project is shared work context, session is a live lane and
turn is a bounded operation.

## The complete scope map

Sessions and turns are the runtime-facing part of a larger coordinate system.
It is not a strict ownership tree: a project is optional, and a session is a
resident lane that can be associated with a project without being owned by the
project store.

```mermaid
flowchart TB
    N["Namespace: authority boundary"]
    P["Project: optional shared work context"]
    S["Session: resident conversation lane"]
    T["Turn: bounded request and work"]
    O["Operation, checkpoint or turn workspace"]
    MP["Memory and plans: turn, session, project or global"]
    R["Resources and artifacts: turn, session or project"]

    N --> P
    N --> S
    P -. may be associated with .-> S
    S --> T --> O
    N --> MP
    N --> R
    P --> MP
    P --> R
    S --> MP
    S --> R
    T --> MP
    T --> R
```

| Identity or scope | What it means | Typical lifetime | Important rule |
| --- | --- | --- | --- |
| **Namespace** | Authority/tenant boundary for a caller and its data. | Defined by host identity and retention policy, not by one conversation. | Authenticated transports bind it from caller policy; a request cannot widen it. |
| **Project** | Optional shared work context that can span several sessions. | Durable until explicit data-retention/deletion policy removes it. | Required when project-scoped memory, plans or resources are requested. Closing a session does not delete project state. |
| **Session** | A live runtime lane for one conversation or interaction stream. The daemon key is namespace plus session ID. | Reset, close, process exit or host eviction. | Serializes its active turns; it may carry a project association but is not the project store. |
| **Turn** | One bounded request, with cancellation, deadline, tool activity and response. | Terminal response, cancellation or bounded continuation. | Required for turn-scoped state and for resuming a continuation checkpoint. |
| **Operation** | Pending async tool or scheduler activity represented while a turn waits. | Completion, cancellation or terminal failure. | Operational state, not a separate durable memory/plan scope. |
| **Workspace** | Prepared files for research, processing or sandbox execution. | Usually operation/turn-local; project workspace policy may retain a project workspace. | Files become shareable resources only through the resource/artifact boundary. |

### Scope differs by domain

The names are shared deliberately, but not every domain supports every scope:

| Domain | Supported scopes | Meaning of the widest scope |
| --- | --- | --- |
| Memory | `turn`, `session`, `project`, `global` | `global` is still namespace-bound and requires explicit global opt-in when queried. |
| Plans | `turn`, `session`, `project`, `global` | A global plan is still matched within its namespace; it is not cross-tenant state. |
| Resources and artifacts | `turn`, `session`, `project` | A resource has no global scope in the current contract. Its descriptor and blob remain subject to resource authority. |
| Resident runtime | Namespace + session, with a project association | It keeps live lane state rather than defining durable project or global storage. |
| Sandbox/research workspace | Operation/turn, optionally project-backed by host policy | Persistence is selected by workspace policy; it is not implied by a session ID. |

The defaults are intentionally conservative: agent requests default to
session-scoped memory and turn-scoped plans. Requesting project scope requires
a project ID; requesting turn scope requires a turn ID. A host should reject
missing or incompatible identities rather than inventing a broader scope.

## How these identities work together

A client starts or resumes work in a session. The host binds that session to a
namespace and project according to caller policy. The runtime then creates one
turn with its own request, cancellation and plan/resource references. A session
normally serializes active turns so two requests cannot silently mutate the
same live lane at once; other sessions may make progress when capacity allows.

Reset and close are host lifecycle operations. They clear the resident lane and
pending work according to policy, but they do not imply that project-scoped
memory or durable plans are deleted. A client that needs deletion must use an
explicit, authorized data-management operation.

This is why a session reset is not a privacy or retention operation. It removes
live conversational state; durable records remain governed by their own scope,
authority and retention policy. See [State Ownership and Lifetimes](State-Ownership-and-Lifetimes)
for sources of truth and cleanup boundaries, and [Persistence](Persistence) for
the storage consequences.

## Source home

- [Agent scope and default scope selection](https://github.com/peterkallden/llama/blob/master/common/agent/agent-scope.h)
- [Memory scopes and explicit global opt-in](https://github.com/peterkallden/llama/blob/master/common/memory/memory-types.h)
- [Plan scopes and matching rules](https://github.com/peterkallden/llama/blob/master/common/plan/plan-selection.cpp)
- [Resource scope and lifetime contract](https://github.com/peterkallden/llama/blob/master/common/resource/resource-contract.h)
- [Resident session host and manager](https://github.com/peterkallden/llama/tree/master/tools/agent/runtime)
- [Daemon session and operation lifecycle](https://github.com/peterkallden/llama/tree/master/tools/agent/daemon)
