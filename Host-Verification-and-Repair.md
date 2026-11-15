# Host verification and bounded repair

A tool can execute successfully while answering the wrong question. The runtime now
supports declared result requirements, typed evidence and bounded review actions so a
workflow can check what was executed before it publishes a final answer. The model
still interprets the task; host checks establish consistency with that interpretation.

```mermaid
flowchart TD
    A[Original task and scoped inventory] --> B[Model interpretation of required result]
    B --> C[Host checks proposed arguments]
    C --> D[Execute authorized operation]
    D --> E[Check result measures, grouping and coverage]
    E --> F[Draft with exact evidence handles]
    F --> G[Before-answer checks and bounded reflection]
    G -->|accepted| H[Complete answer]
    G -->|budget permits| I[Revise response or acquire declared evidence]
    I --> G
    G -->|cannot resolve| J[Explicit incomplete or failed result]
```

## Workflow declarations

`verification_checks` run `before_tool`, `after_tool` or `before_answer` over typed
JSON-pointer operands: actual arguments/results, successful observations, literals
or bound handoffs. Checks cover presence, equality, membership, counts, dimensions,
status and coverage. Selectors bind a transition or registered tool, preserving step
identity across retries. Package schema 2 prevents older importers silently dropping
these obligations.

Dataset analysis/quality revision v4, introduced in starter package v37, adds
`result_contracts: {"statistics.describe": "statistics.describe.v1"}`. For that operation,
the existing selection inference independently interprets the original request into
`analysis-result.v1`: dataset, columns, measures, grouping and requested coverage.
The envelope is plan metadata, not an extra provider argument. SQLite and Cozo preserve
its source/version bindings. Subsequent repairs retain the original requirement.

Before execution, dataset/columns/grouping must match. Afterwards, requested measures
and actual coverage must match. Before an answer, mandatory claims refer to the exact
successful observation and JSON position. A null mean remains undefined; it cannot become
zero. A partial scan carries a required limitation. Unknown schema is not an inferred
numeric schema. Bounded retained evidence and claim-context limits fail explicitly
rather than omitting mandatory facts.

## Repair and completion

Compact review can accept, revise the response, request plan/evidence repair, or stop
within existing assurance actions. Actual reviews count against `max_reflection_rounds`;
a rejected draft cannot become accepted when the counter expires. A rewritten draft
needs another available review. `max_tool_batches` covers initial execution and repair.
Negative reviews retain draft/evidence fingerprints and block unverified completion
across resume, including when a later caller disables reflection.

A one-action route can ask the existing planner for bounded additional read-only steps
inside its original scope, route and fixed bindings. Directed workflows can continue
only through declared host transitions. Completed writes are not silently replayed.
Cancellation, invalid format, denied policy, exhausted budget and absent continuation
retain separate failure meanings. Unaccepted outputs do not become successful learning
examples.

Terminal workflows can now declare a separate `review_only` choice for evidence repair
while the task is active. Its reachable path uses authorized reads unless an exact
transition opts into `review_mutation_allowed`. This permits declared repair of unfinished
scope/report work, with normal policy/CAS/budget checks; it does not reopen accepted plans.
An answer-review round is refunded only after executable repair is admitted, followed by
a fresh verdict. Descriptive `next_action` alone is not executable repair.

`continuation-context.v1` exposes remaining execution/tool/step/revision capacity and typed
failures to ordinary and phased planning. Unchanged retries need explicit eligibility;
non-retryable failures cannot be reset by assigning a new step ID. Declared no-progress
metadata and bounded repeated-read checks can trigger one reconsideration of the existing
choice. A limit preserves mandatory work and returns unfinished status.

The compact evidence projection prioritizes successful observations and preserves whole
facts, explicit empty/null values, reference identity and omission markers. Host checks
use canonical structured results, not that rendered prose. Consistent requirements,
arguments and results still do not prove the model understood the user's intended source
or every sentence of free prose.

See [Synthesis and review](Synthesis-and-Review) for the shared completion contract,
persistent issue checklist, excerpt assessments and separate unapproved draft delivery.
See [Development methods](Development-Methods) for dependency-ordered phase repair.

## Verification boundary

The source notes for the 2026-10-25 repair/result-contract additions explicitly record
authored checks without compilation or execution for those changes. Older passing
contracts and an earlier failed Qwen workflow smoke do not verify this implementation.
This wiki review confirms current source paths; it adds no runtime/model test result.
Reimport updated starter definitions and restart with the intended binary before
expecting new obligations in an existing installation.

## Source anchors

- [Host verification, review and repair contracts](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-host-verification-and-repair.md)
- [Workflow grounding and step-bound result requirements](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-workflow-grounding.md)
- [Typed workflow verifier](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/plan/plan-workflow-verification.cpp)
