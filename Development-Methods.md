# Development methods and phase review

The starter library now supplies phased methods for repository investigation,
implementation, regression repair and compile/runtime diagnosis. A method can finish
with a diagnosis when that is the requested outcome; its template does not authorize
editing, commands, tests or web access. The ordinary planner chooses bounded work inside
the current tool envelope.

## From method to executable slice

```mermaid
flowchart TD
    A[Select authorized method and outline] --> B[Assess phases and dependencies]
    B --> C[Host issues ready phase handles]
    C --> D[Planner selects phase and bounded steps]
    D --> E[Validate bindings, policy and remaining budgets]
    E --> F[Execute or reason and retain observations]
    F --> B
    B -->|all accounted for| G[Final synthesis and answer review]
    B -->|blocked or exhausted| H[Explicit unfinished outcome]
```

Starter package v49 supplies `repository-change-v5`, `regression-repair-v5`,
`repository-investigation-v3`, `development-compile-diagnosis-v2` and
`development-runtime-diagnosis-v2`. They replace the older current starter definitions,
while saved task history and authorized historical library receipts remain intact.
The small built-in fallback no longer installs development methods: import the JSON
starter package, with an embedding model when its procedures require one.

These methods use `phase_review_required` on a retained `blueprint_outline`, rather
than a one-action development graph. The model assesses exact phases as `satisfied`,
`not_needed`, `remaining` or `blocked`, with explanation and existing evidence. The host
checks IDs, dependencies and provenance and saves `method_phase_review` observations.
SQLite/Cozo retain that progress. A phase decision is not a build receipt or proof of a patch.

The host derives a dependency-ready frontier. The planner chooses a request-local `pN`
handle (`phase pN` in DSL, `method_phase` in JSON) and proposes ordinary steps. Reflection
can identify several unresolved phases; it does not have to invent executable work in
its descriptive `next_action`. A phase may require reasoning only. Final acceptance still
requires every phase to be accounted for; disabling review cannot close pending phases.

## Repair, budgets and repeated work

New steps have fresh execution identities. Replacing a failed call requires an issued
`repair` handle and preserves its tool, dependencies, evidence requirements and provenance.
Host-owned handles are restored to exact durable IDs before persistence. Incorrect slice
proposals receive at most one bounded correction with the validation error; they cannot
execute partially or widen authority.

`continuation-context.v1` reports remaining execution rounds, tool calls, plan revisions
and new-step capacity, plus typed failure context. Both successful and failed dispatched
calls consume budget. An unchanged retry requires explicit host eligibility and is bounded
per failed call fingerprint; replacing a node cannot reset its retry allowance. No remaining
execution round means no continuation planner call or reset of failed work.

The method guard rejects a third consecutive equivalent read in one unresolved phase
when two completed same-argument calls in a known turn have identical complete saved
results. Changed arguments/pagination, changed results or an intervening different operation
remain possible. A corresponding guard bounds repeated reasoning-only continuations.
These checks do not establish semantic equivalence or general source freshness.

Methods keep source snapshots, patch receipts and post-change verification where those
tools are authorized. Denied, unavailable or unrequested verification is recorded honestly.
Material knowledge gaps use existing research escalation and return evidence to the same
task, without a separate subworkflow engine. See [Source code analysis](Source-Code-Analysis).

## Optional comprehension maintenance

`comprehension-refresh-v1` proposes compact Purpose/Invariant/Dependencies/Change-hazard
notes linked to inspected sources. Opt-in `repository-change-v5-with-comprehension` and
`regression-repair-v5-with-comprehension` append that maintenance after development phases.
No autonomous worker starts. Failed/unavailable verification blocks maintenance as declared.

Hard `execution.tool_limits.v1` constraints count persisted and new reserved steps,
including failures. The comprehension method permits at most three description steps and
ten graph lookups; its ten-subject/depth-one frontier remains a model instruction, not
a host entity-count guarantee. Notes stay proposals. See [Project context graph](Project-Context-Graph).

## Configuration and verification

Import the intended starter library, select an eligible development method and expose
only the needed read/write/development capabilities. Existing execution, tool and plan
revision budgets govern phases; final-answer wording reviews keep their separate budget.
Review a paused method through [Continuation and checkpoints](Continuation-and-Checkpoints)
before starting another bounded user turn.

Source includes model-free method/prior-work smokes and SQLite/Cozo contracts. Their
presence is not a current pass record or live model-quality result; this wiki review
does not build or run them.

## Source anchors

- [Development phases, recovery and starter v49](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-workflows.md#development-methods-and-knowledge-gaps)
- [Phase validation and continuation](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/method-phases.cpp)
- [Starter package](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/examples/agent-bootstrap-workflows-v1.json)
