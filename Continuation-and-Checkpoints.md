# Continuation and Checkpoints

There are now two related paths: an automatic continuation inside the accepted turn,
and a later user turn that selects unfinished prior work. They have different budget
and plan identities. Neither treats old execution authority as a new permission.

## Within the accepted turn

```mermaid
flowchart LR
    A[Bounded inference slice] --> B[Limit or context-pressure boundary]
    B --> C[Compact working-state projection]
    C --> D[Resume same plan and turn]
    D --> E[Terminal result or bounded checkpoint]
```

The checkpoint carries turn and plan identity, plan revision, active step or
next action, sequence, reason and bounded resource/chunk references. A changed
plan revision cannot silently resume stale work. `max_continuations` limits
automatic slices; exhaustion returns an incomplete result rather than claiming
success.

Cancellation and deadlines are checked before the next slice. Continuation is
not a new queue item, second plan, memory record or parallel cancellation
mechanism.

Workflow handoff resolution distinguishes actual transition, not applicable and failed.
Only actual transitions consume the handoff budget. A durable no-further-route closure
is scoped to the route and evidence fingerprint; new evidence invalidates it. Applicable
mandatory work blocked by budget remains pending, rather than becoming permission to answer.

## A later turn and successor plan

```mermaid
flowchart LR
    A[Saved unfinished plan and last review] --> B[New user turn selects prior work]
    B --> C[Validate scope, version and evidence lineage]
    C --> D[Resolve current route and permissions]
    D --> E[Successor plan with own turn and budgets]
    E --> F[Reuse valid evidence and assess unresolved phases]
    F --> G[New bounded execution and review]
```

`prior-work.v2` binds predecessor ID/version/evidence fingerprint, method outline and
phase review. The predecessor journal remains unchanged. The model selects compatible
prior work through ordinary plan selection; the host creates/binds the successor and
checks the currently authorized method revision. A changed or unavailable route requires
normal selection and prevents automatic phase transfer. Old v1 records remain historical
context. A user action starts this path; budget exhaustion does not launch it autonomously.

The lineage resolver checks namespace, project, session, source version/fingerprint,
missing references and cycles, with a 32-plan depth bound. Planning, reasoning, drafting
and review receive a transient read view carrying the actual owning plan/version/observation.
It is never scheduled or copied into a successor execution journal. Current-turn evidence
has presentation priority. Model operations still address the real active plan.

## Integrity is separate from current validity

The host callback `prior_evidence_is_current` initially supports repository/workspace text
reads with saved SHA-256. It checks authorized canonical paths, regular-file identity,
the 64 MiB source bound and current bytes. Matching lineage alone is not a freshness check.
Other observation kinds remain historical unless their host supplies a validity check;
Git logs, external search and runtime snapshots do not automatically become current.

Compatible `satisfied`/`not_needed` phase decisions can be restored before the first new
slice; blocked phases need reassessment. Changed evidence reopens inherited decisions,
and reopening prerequisites invalidates dependent completion. Unresolved issue IDs survive,
but previous excerpt approvals and issue evidence attachments require fresh grounding.
Host-only checkpoint/outline/review records cannot be forged by model plan operations.

SQLite/Cozo retain references and phase metadata; source checks run again on re-entry.
Existing smokes use deterministic planners/reviewers and do not establish live model quality.
See [Development methods](Development-Methods) and [Synthesis and review](Synthesis-and-Review).

## Source home

- [Prior-work design and evidence reuse](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/prior-work-continuation.md)

- [Continuation contract](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/agent-continuation.h)
- [Working state and turn summary](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent)
- [Resident turn and session execution](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/runtime)
