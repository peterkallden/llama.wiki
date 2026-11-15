# Synthesis, completion and review

Saving a report, finishing scheduled operations, having enough evidence and accepting
an answer are distinct facts. The shared synthesis contract makes these distinctions
visible to drafting and reflection while retaining the existing plan/research owners.

| Dimension | Meaning |
| --- | --- |
| Work | Pending, complete or bounded-complete, with remaining mandatory obligations. |
| Evidence | Unknown, sufficient, partial or insufficient; research retains coverage/assessment authority. |
| Artifact | A saved immutable report can remain unreviewed or have disclosed coverage gaps. |
| Review | Accepted, unresolved, paused by a host budget, or blocked by a validated review verdict. |

`common_agent_synthesis_state` binds plan/version, evidence fingerprint, completion,
partial-answer policy, research stop reason and continuation resolution. Draft and review
receive the same mandatory completion context. The reviewer sees the full draft; the
allocator reduces optional observations first. If the complete mandatory review cannot
fit with its output reservation, it fails before inference rather than judging unseen text.

## Bounded completion

A partial answer is allowed only when mandatory work is closed and the existing evidence
policy permits it. Unread full text, missing URLs and failed HTTP requests must remain
distinct limitations. A saved report result exposes `report_status: saved`,
`coverage_status: limited|no_recorded_gaps` and `review_status: unreviewed`; its older
`complete` flag describes coverage, not approval or whether storage succeeded.

Continuation resolution distinguishes an actual transition, no applicable transition
and failure. Only a real transition consumes the global handoff allowance. A host closure
observation binds the route segment, terminal state and evidence fingerprint; new evidence
invalidates it. A mandatory applicable handoff denied by budget remains unfinished.

## Checklist and excerpt review

Reviews retain up to four blocking issues, four advisory notes and four resolved issue IDs.
Host-issued issue identities survive revision/restart. Every structured later review must
resolve or retain earlier blockers; omission does not clear one. Acceptance cannot retain
blockers, while response revision needs a blocking correction rather than a style preference.
Legacy guidance-only review remains readable under the same conservative semantics.

```text
reflect revise
assurance_action revise_response
issue description="Missing limitation" correction="Disclose unread full text" previous_issue_id="review-1-1"
advisory "A shorter heading would also work"
```

Optional `parts` assessments identify up to eight exact excerpts from successful resource
reads. The host checks the literal excerpt, evidence refs and content fingerprint. A
`reviewed` excerpt is the model's scoped assessment, not factual certification or approval
of unseen text. Reuse requires the same source/support fingerprints; a changed chat draft
alone does not invalidate unchanged report content. Blocking issues remain independent.

## What reaches the user

```mermaid
flowchart TD
    A[Complete generated draft and current evidence] --> B[Bounded review]
    B -->|accepted| C[Accepted response]
    B -->|feasible work and budget| D[Declared repair or response revision]
    D --> B
    B -->|host budget exhausted| E[Paused, unsuccessful; explicit continuation offered]
    B -->|validated blocked verdict| F[Blocked, unsuccessful; reason retained]
    E --> G[Optional clearly marked unverified draft]
    F --> G
```

Optional `unverified_draft` carries complete text, stop reason, plan and draft/evidence
fingerprints plus outstanding issues. The ordinary response stays empty and `ok` remains
false. Cancellation, transport failure or incomplete generated text does not automatically
produce such a draft. The web client labels it **Ej godkänt utkast**, including on reload.
It differs from an accepted answer that accurately discloses partial evidence.

`review_progress` carries accepted/paused state, excerpt assessments, remaining work and
follow-up. A validated `fail_bounded` verdict can also provide `blocked_reason`, retaining
`accepted: false` and `paused: false`; it cannot schedule execution or complete mandatory
steps. The UI distinguishes blocked work from infrastructure errors and budget pauses.

Display-only draft/review records use scoped conversation resources excluded from normal
accepted model history and compaction. A validated blocked outcome additionally retains
an explicitly unfinished host review in conversation context; that assessment is untrusted
context, not a completed operation. A later user turn may choose compatible prior work
with current authority and new budgets. See [Continuation and checkpoints](Continuation-and-Checkpoints).

## Source anchors and evidence boundary

- [Synthesis, checklist and draft delivery](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/synthesis-review.md)
- [Excerpt review and blocked outcomes](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-workflows.md#partial-report-review-and-bounded-continuation)
- [Typed completion projection](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/synthesis-state.h)
- [Host verification and repair](Host-Verification-and-Repair), [Web client](Web-Client)

The source provides contracts and model-free smokes but explicitly distinguishes prepared
verification from executed results. This page adds no current build, browser or model pass.
