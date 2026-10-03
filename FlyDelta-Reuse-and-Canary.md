# FlyDelta reuse and canary

FlyDelta can reuse a prior, compatible experimental direction without turning
it into an active runtime setting. Reuse and canary deployment are both
host-owned, bounded lifecycle operations layered on top of the same durable
review journal.

## Reuse comes before a fresh search

Session candidates remain immutable. A project-scoped candidate index projects
the lifecycle journal and performs a reference-only lookup. It requires the
same namespace and project plus exact behaviour, applicability, model,
tokenizer/template, capture-layout and Oracle identities.

~~~mermaid
flowchart LR
    R[Resolved host-approved TeachingRelation] --> I[Project candidate-index lookup]
    I -->|compatible ready family| C[Reuse existing WHAT as challenger]
    I -->|no reusable family| M[Normal capture and synthesis]
    C --> D[Local diagnostics-first WHERE and HOW-MUCH probe]
    D --> O[Same host Oracle and counterfactual path]
    M --> O
~~~

The reused direction is only a WHAT prior. WHERE and HOW-MUCH are still
local, bounded probes; a failed reuse falls back to ordinary capture,
synthesis and search. Reuse never activates an artifact or creates a second
evidence store.

## First canary admission

When canary routing is enabled in `policy` mode, a generalized immutable
revision may receive a limited first canary after a host-approved resolved
relation with contrast/control material, a compatible profile binding and
compatible `IMPROVED` or `SOLVED` progress without regression. The admission
is deliberately progress-only:

~~~text
resolved relation
  -> reusable challenger or new synthesis
  -> diagnostics-first bounded search
  -> full-generation Oracle/counterfactual result
  -> new immutable model-level revision
  -> durable approve_canary + stage_canary
  -> bounded progress-only cohort
  -> retain, expand, close or later promotion-backed activation
~~~

The default first envelope is bounded to 500 basis points, six evaluated
observations and eight hours. It cannot become `active`. Active promotion
still needs the separate promotion-backed evaluation and explicit lifecycle
operation.

## Canary is not active

A normal request resolves active bindings only. A canary is available solely
through explicit request-scoped `canary_evaluation` authority and a durable,
unexpired review envelope. The host deterministically assigns matching turns
using a stable allocation key, canary event and binding context; the model
cannot choose a cohort.

Each envelope records the binding/candidate revision, scope, traffic budget,
expiry, model compatibility, Oracle/policy revision, baseline deployment and
rollback target. Missing identity, incompatible layout, exhausted budget or an
expired envelope falls back immediately to active-only resolution.

The policy may retain, expand only to the next configured scope/traffic step,
close, or request promotion. `HARMED` closes only the affected candidate family
or strategy revision. A close or rollback changes a journaled binding, never
the immutable artifact itself.

## What is automatic and what is not?

| Operation | Current behaviour |
| --- | --- |
| Candidate-family lookup | Automatic, read-only and project-scoped |
| Reuse as a bounded challenger | Automatic only after a host-approved resolved relation |
| First progress-only canary | Available only in enabled `policy` mode and after durable worker evidence |
| Cohort allocation | Host-owned and deterministic |
| Activation to active | Never implied by reuse or progress-only canary |
| Promotion-backed activation | Separate host policy and explicit lifecycle gate |

See [Configuring FlyDelta](FlyDelta-Configuration) for the canary policy
fields and [FlyDelta sideband learning](FlyDelta-Sideband-Learning) for the
overall lifecycle.

Source: [FlyDelta design](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-flydelta.md).
