# FlyDelta sideband learning

FlyDelta is an experimental, host-controlled way to investigate a narrow
model behaviour without changing the base GGUF or training a LoRA. It makes a
small, reversible activation-steering sideband, evaluates it under bounded
controls, and keeps the result as a versioned experimental artifact. The host
alone provides evidence, runs model work, schedules later slices and decides
whether anything is ever promoted or activated.

~~~text
model output is not evidence
search utility is not learning credit
learning credit is not promotion
promotion is not activation
~~~

It is therefore complementary to the slower adapter path:

| Need | Primary destination |
| --- | --- |
| Fact, preference or project context | Scoped memory or resource |
| Repeatable method | Procedure or blueprint |
| Broad, repeated model deficiency with a reviewed corpus | Offline QLoRA/LoRA candidate |
| A narrow, recognizable behaviour with certified contrasts | FlyDelta experiment |

## What is being learned?

FlyDelta does not update model weights. It searches for a direction in the
model's hidden representation, where to apply it, and how strongly to apply
it. The durable result is a compatible experimental sideband artifact, not a
new base model.

Three questions remain deliberately separate:

~~~text
WHAT       a direction or a host-synthesised concept direction
WHERE      a layer or bounded layer region selected by Whirlpool
HOW MUCH   a scale, profile or coefficient selected by bounded controls
~~~

The normal evidence path aggregates compatible behaviour deltas into a
candidate direction. The concept path starts with a host-approved semantic
concept and produces the same kind of direction material. Once made, both use
the ordinary FlyDelta search, verifier and lifecycle gates.

## Components and ownership

~~~mermaid
flowchart LR
    T[Completed turn or approved source] --> L[Learning transaction and host relation]
    L --> E[Shared adaptation evidence]
    E --> C[Capture candidate and manifest]
    E --> M[Teaching-material accumulator]
    C --> Q[Reference-only FlyDelta queue]
    M --> Q
    Q --> W[One bounded worker slice]
    W --> H[Daemon model host and common batch arm host]
    H --> S[Durable search or phase state]
    S --> D[Experimental direction or sideband artifact]
    D --> V[Host verifier and lifecycle review]
    V --> R[Candidate registry]
    R --> A[Explicit canary or activation snapshot]
~~~

The worker receives references and compatibility fingerprints, never raw
prompts, credentials, tool output or hidden-state tensors in its queue entry.
It performs one slice, persists its state, returns a typed next action and
stops. The daemon scheduler may later enqueue the next reference-only job; it
does not recursively run the next phase in the same evaluation.

The daemon now uses a reuse-first observer. A host-approved relation first
looks for a project-compatible candidate family; a hit reuses the previous
WHAT direction as a bounded challenger, while WHERE and HOW-MUCH are searched
locally again. A miss follows the ordinary capture/synthesis path. See
[Reuse and canary](FlyDelta-Reuse-and-Canary).

## Evidence and material state

The host classifies a relation by behaviour, source, scope, baseline,
candidate, verifier and transaction references. A safe `UNKNOWN` or `NEUTRAL`
result can be useful search material, but only a known host-verified `HELPED`
outcome can create positive learning credit.

~~~mermaid
stateDiagram-v2
    [*] --> observed
    observed --> durable_transaction: collection and scope gates pass
    durable_transaction --> diagnostic: no certified contrast
    durable_transaction --> certified_relation: host accepts identity and verifier refs
    certified_relation --> capture_candidate: eligible evidence source
    certified_relation --> teaching_relation: correction, procedure or taught concept
    capture_candidate --> capture_manifest: bounded host capture
    teaching_relation --> relation_ready: compatible relation set
    relation_ready --> trajectory_ready: matched baseline, conditioned and control captures
    trajectory_ready --> synthesis_ready
    diagnostic --> [*]
~~~

The teaching-material accumulator groups only compatible relations: the
teaching key and behaviour key must agree, as must model, tokenizer, template,
capture layout, context, scope and verifier identity. It distinguishes
relation-ready from trajectory-ready. The former schedules a bounded concept
capture; only the latter may schedule concept synthesis.

## Search state machine

All listed phase callbacks are connected through the production daemon model
host. They remain conditional on the required host callbacks, durable state
resolvers and material references being available. A configured but incomplete
host reports an unavailable or idle capability; it does not invent captures,
directions or outcomes.

The execution boundary is diagnostics-first. Arms initially use prompt
evaluation, capture and teacher-forced scoring; only the small ranked frontier
is re-run with fresh full generation and host verification. Geometry, margin
and semantic progress are useful for ranking, but only the full-generation
counterfactual pair can produce `HELPED`, `HARMED`, `NEUTRAL` or `UNKNOWN`.

~~~mermaid
stateDiagram-v2
    [*] --> Whirlpool
    Whirlpool --> Bootstrap: selected safe local region
    Bootstrap --> BootstrapZoom: rank-one local refinement
    BootstrapZoom --> AdaptiveAlpha: useful rank-one response remains
    AdaptiveAlpha --> BootstrapZoom: bounded continuation remains useful
    BootstrapZoom --> Shallow: natural evidence rank opens capacity
    AdaptiveAlpha --> Shallow: natural evidence rank opens capacity
    Shallow --> Deep: capacity and positive UtilityGate
    Deep --> TFOlite: positive Deep utility
    BootstrapZoom --> Orthogonal: rank-one plateau
    Orthogonal --> Shallow: natural rank-two evidence arrives
    Orthogonal --> Augmentation: no useful residual axis
    Augmentation --> ConceptCapture: terminal branch and relations ready
    ConceptCapture --> ConceptSynthesis: matched trajectories ready
    ConceptSynthesis --> Bootstrap: grafted direction starts an ordinary slice
    BootstrapZoom --> Retain: no justified further work
    Shallow --> Retain: no justified further work
    Deep --> Retain: no justified further work
    TFOlite --> Retain
    Retain --> [*]
~~~

The diagram shows allowed transitions, not automatic escalation. The governing
rule is:

~~~text
evidence depth  -> maximum search capacity
observed utility -> whether that capacity may be spent
host outcome     -> learning and promotion credit
~~~

`search_rank` may grow through experimental escapes; `evidence_rank` cannot.
An orthogonal or augmentation result can be promising without making a
candidate eligible for promotion. Natural compatible evidence with effective
rank at least two opens Shallow; it clears a stale rank-one escape intent.

## Phase algorithms

| Phase | Purpose and algorithm | Result |
| --- | --- | --- |
| Whirlpool | Bounded region and layer/scale probes find WHERE a direction may help. | A safe local continuation; `HELPED` is preferred, but a diagnostic safe arm may guide a later experiment. |
| Bootstrap | Small rank-one intervention experiment over the selected region. | Initial WHAT/WHERE/HOW-MUCH surface and a bounded plan. |
| BootstrapZoom | Persistent local profile and scale refinement of the rank-one Bootstrap surface. | Resume state, retained safe trials and a next action. |
| AdaptiveAlpha | Geometric alpha expansion, bounded golden-section zoom and, after a verified improvement, an optional minimum-effective bracket. | A better bounded dose or `range_not_exhausted`; it is not a new worker lane or evidence. |
| Shallow controls | A small rank-two basis with cheap control evaluations. Requires at least two compatible samples and effective rank two. | Robustness signal for a small natural basis. |
| Deep controls | A larger stable basis and broader bounded controls. Requires at least six compatible samples, rank two and valid geometry/condition bounds. | Evidence-supported surface ready for an optional coefficient step. |
| TFO-lite | Bounded coefficient proposals over the Deep basis, after positive Deep utility. | A tested mixture, not automatic activation. |
| Orthogonal residual search | At a rank-one plateau, fit a residual from actual bounded intervention descriptors and probe positive/negative residual arms. Decision margin is preferred; geometry is a fallback. | At most one experimental second search axis. |
| Representation augmentation | Qualify host-owned donor context, capture target and target-plus-donor, form the residualised latent delta, then run V0 controls. | A local experimental surface; it never raises natural evidence rank. |
| Causal residual patch | An isolated request-scoped layer-input experiment used by a smoke. | Diagnostic causal evidence only; it is not FlyDelta activation or lifecycle. |

Bootstrap, Shallow and Deep have different ceilings, not different authorities:

| Search depth | Evidence gate | Maximum bounded work |
| --- | --- | --- |
| Bootstrap | One learning-eligible `HELPED` sample or a rank-one evidence surface | Up to 4 region arms plus rank-one BootstrapZoom/AdaptiveAlpha; no coefficient search |
| Shallow | At least 2 compatible samples and effective rank at least 2 | Up to 8 region arms, 4 coefficient proposals and 1 full arm |
| Deep | At least 6 compatible samples, effective rank at least 2, stable geometry and valid condition bound | Up to 32 region arms, 16 coefficient proposals and 3 full arms; TFO-lite may be considered |

## Rank-one escape paths

When a locally useful rank-one surface plateaus, the worker may inspect one
new axis. It first tries an orthogonal residual; alpha-only trials cannot
pretend to form a second axis. Failed or unsafe arms do not become evidence.

If no useful residual exists, representation augmentation can add a
host-qualified context difference:

~~~text
target plus donor capture - target capture
  -> residualise against the permitted natural-evidence surface
  -> existing surface / donor residual / positive and negative combination controls
  -> local Whirlpool recenter
~~~

The residual is built as `(I - P_Q)c`, where `Q` is the permitted natural
evidence surface. In the initial policy, a failed orthogonal axis is not
combined with the donor residual. Donor qualification is a search admission
decision, not a promotion decision.

## Concepts and synthesis

A concept is a host-approved, reusable semantic target such as an explicit
correction, a procedure behaviour or another verified contrast. It is not a
free-form vector requested from the model.

For each extraction run, the host supplies a bounded ConceptSpec with behaviour
identity, extraction identity, procedure and verifier references, model and
tokenizer/template/layout fingerprints, scope and redaction attestation. It
also supplies host-verified matched captures:

~~~mermaid
flowchart LR
    W[Persisted local WHERE anchor L] --> B[Baseline capture at L]
    W --> C[Conditioned capture at L]
    W --> K[Control capture at L]
    B --> R[Control-residualised trajectory]
    C --> R
    K --> R
    R --> X[Raw, trimmed or diagonal-whitened rank-one candidate]
    X --> G[Persist experimental graft direction]
    G --> F[Ordinary FlyDelta Bootstrap search at L]
~~~

Concept synthesis is a builder, not a separate intervention runtime. It
creates a direction candidate with `origin=host_taught_extracted` and
`experimental_only`. The resulting graft replaces WHAT while preserving the
durable local WHERE anchor and BootstrapZoom HOW-MUCH state. It then re-enters
ordinary Bootstrap, so it still faces normal layer, dose, margin, verifier and
lifecycle gates. The graft itself adds no evidence rank, learning credit or
promotion status.

The current synthesis frontier can preserve two comparable candidates: a raw
`control_residualized` candidate and a raw `positive_prototype` candidate.
Each gets its own ordinary search job. Host-labelled undesired material can
also yield `negative_repulsion = control - negative`, but only as a paired
contrast/basis component beside verified positive material; it never enters
the rank-one frontier or becomes a standalone candidate.

For a multi-layer selected region without a durable anchor, concept capture
fails closed in the ordinary graft. An explicit host-scheduled localization challenge
can capture the approved material separately across authorized layers and synthesize a
family of layer-bound realizations. Whirlpool can then re-evaluate WHERE within that
family; one layer's vector is never silently reused at another. See [Concepts and synthesis](FlyDelta-Concepts-and-Synthesis).

## Lifecycle and activation

Every alpha, layer, coefficient or direction trial is an experimental search
record. A helpful result asks for repeatability and candidate review; it never
silently changes a served model.

~~~mermaid
stateDiagram-v2
    [*] --> experimental
    experimental --> review_candidate: host-verified helpful result
    experimental --> retained: useful diagnostic or incomplete evidence
    experimental --> rejected: harmful result
    review_candidate --> candidate: repeatability and holdout review pass
    candidate --> canary: explicit registry transition
    canary --> active: explicit activation
    candidate --> rejected
    active --> retired: explicit retirement
~~~

An experiment champion is not automatically the active sideband. Promotion
requires the same profile, fixture and verifier identity, a host-verified
lift, holdout/no-regression evidence and a positive comparison with the
current champion. Activation creates an immutable request snapshot; later
turns are unactivated unless the host selects a compatible active artifact
again.

### Host promotion gate and activation boundary

The host-owned promotion contract and `common_flydelta_sideband_controller` are
implemented. The controller validates the promotion summary, evaluation report,
compatibility and an explicit host-approval input before it can move a manifest
to `canary`. A second explicit host approval is required for `canary -> active`.
Retire and revoke are separate operations.

| Step | Current responsibility |
| --- | --- |
| Experimental arm -> review candidate | Evaluator and host verifier |
| Candidate -> eligible summary | Promotion policy thresholds and host evaluation report |
| Eligible -> canary | Implemented controller, only with explicit host approval |
| First progress-only canary | Policy-driven admission after durable worker evidence, when configured |
| Canary -> active | Implemented controller, only with separate explicit host approval |
| Automatic active promotion or activation | Deliberately disabled |

In other words, the safety gates are present. The daemon can optionally stage
only a progress-only first canary under a narrow policy; it cannot make a
completed search or a `HELPED` result change the live model.

### Policy-driven first canary

There is now one intentionally narrow automatic operation: with configured
`policy` canary routing, the daemon may admit a new generalized revision to a
durable, progress-only first canary after the worker has persisted its
counterfactual report. It uses the review journal and does not change an
active binding. Progress-only canaries cannot become active; later
promotion-backed evaluation and explicit lifecycle approval remain mandatory.
See [Reuse and canary](FlyDelta-Reuse-and-Canary).

## Learning credit and execution validity

Full generation must finish within its token budget before the host verifier
can supply a semantic result. An exhausted arm records
`generation_token_budget_exhausted` and `host_evaluated=false`; an intentional
zero-token diagnostic remains capture/scoring work.

Only an executed, known baseline failure paired with an executed, known
candidate pass produces learning-eligible `HELPED`. Both failures remain
`UNKNOWN`. Evidence-depth admission then checks behavior, model/context,
capture layout and layer identity. Positive margins, semantic progress and
selected arms do not establish this credit. Synthetic replay and forced rank
sweeps retain experimental provenance and cannot open the production
Shallow/Deep evidence gate.

## Deep/TFO execution and Oracle contracts

Eligible Deep coefficient waves, including TFO-lite in `deep_controls`, now
use a shared FP32 basis and per-sequence coefficients. The resident backend
composes a wave once and reuses compatible device material across diagnostic
capture, scoring and full generation. Other phases keep the sparse/dense path.
This changes overlay execution cost and lifetime, not evidence depth or search
policy. See [Algorithms](FlyDelta-Algorithms) and [Configuration](FlyDelta-Configuration).

Oracle dispatch now distinguishes dataset semantics, native tool contracts,
OpenAPI schema/operation contracts and workflow/blueprint contracts. JSON and
DSL calls normalize into the same host contract. A schema-valid call is not
automatically proof that it accomplished the task. The selected-candidate
descriptor and traces retain strategy, estimator, source material, selection
evidence and verifier provenance through worker persistence.

## New experimental admission and proposal paths

Host-approved positive-only concepts now use separate material/geometry admission, with
no behavioral credit at capture/synthesis. They still require normal intervention baseline
and Oracle checks; see [Concepts and synthesis](FlyDelta-Concepts-and-Synthesis).
Optional TFO sensitivity proposals reuse bounded coordinate measurements through a C++
host seam, default off; see [Algorithms](FlyDelta-Algorithms).

Execution identity now derives from the actual resident model shards/templates and
conservative tokenizer/runtime fingerprints. Mismatched historical captures are rejected,
never relabelled. Reference-based host concept admission uses the same queue and stores.
Authored integration contracts do not establish GPU execution or learned improvement.

## Current status

The daemon connects the bounded phase chain through existing queue, model host,
search and lifecycle seams. That source wiring does not establish every phase's
current model behavior or restart reliability. Automatic
credit, promotion, sideband selection and activation remain disabled by
default. Absence of a required model callback or durable resolver is a safe
idle/unavailable state, not a partial execution.

## Partial progress, dosing and durable continuation

Original per-arm execution/verifier observations, paired outcome and semantic progress
are retained separately. Two strict failures remain `UNKNOWN`, even if a candidate
improves tool selection while arguments still fail. A provisional anchor needs known
regression coverage and strict preservation of already achieved goals; a larger score
alone cannot replace it. Legacy dataset progress without complete control coverage
cannot establish that safety condition.

The daemon persists a reconstructible basis and applied coefficients, objective and
policy/calibration identity, then records continuation intent in the existing journal.
BootstrapZoom trial state and Deep anchors remain separate owners. Coordinate/TFO search
can resume its permitted center against the original unsteered baseline. Historical
guidance freezes per-wave history and distinguishes local progress from independent
cross-fixture evidence. See [Outcome guidance](Outcome-Guidance).

One daemon process owns the local queue directory through an OS lock. Durable worker
commit intent precedes host effects and queue acknowledgement; recovery replays those
idempotent effects before claiming new work. Checkpoint resources are published and read
back before continuation intent is committed. Cancelled parents do not auto-continue.
Logical arm reservations, physical starts/completions and queue-job attempts are separate;
unresolved physical work is not refunded as if it never ran. The queue defaults to at
most three complete execution attempts. Model-backed crash recovery remains a distinct
verification requirement.

New daemon coefficient searches default to calibrated `direction_dose`; operators must
provide compatible host-approved calibration or explicitly choose `raw_coefficients`.
Earlier Bootstrap phases do not share that calibration requirement. See
[Dose and experiments](FlyDelta-Dose-and-Experiments) for physical units and comparisons.

The [2026-10-28 verification snapshot](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-flydelta-verification-2026-10-28.md)
records a successful build, mixed CTest outcomes and neutral/unavailable model comparisons.
It predates later localization, continuation and TFO changes. It is not evidence of
improved current steering, dose quality or fewer probes.

## Detailed guides

- [Architectural model](FlyDelta-Architectural-Model) explains FlyDelta as
  host-verified low-dimensional, stagewise representation control.
- [Algorithms](FlyDelta-Algorithms) explains the mathematical and bounded
  search primitives used in each phase.
- [Concepts and synthesis](FlyDelta-Concepts-and-Synthesis) explains the
  host-taught contrast path and graft hand-off.
- [Reuse and canary](FlyDelta-Reuse-and-Canary) explains project-scoped reuse,
  bounded policy admission and deployment safety.
- [Configuration](FlyDelta-Configuration) gives a conservative host setup and
  the actual configuration fields.
- [Dose and experiments](FlyDelta-Dose-and-Experiments) explains calibration, requested/applied measurements and matched model reports.
- [Historical outcome guidance](Outcome-Guidance) explains statistical ordering, progress and qualification.
- [SemiOracle](SemiOracle) describes bounded rule-based verification and its
  evidence/teaching ingress.
- [Model adaptation](Model-Adaptation) describes projection of approved
  FlyDelta relations into offline SFT/DPO corpora.

## Source anchors

- [FlyDelta design and phase contract](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-flydelta.md)
- [FlyDelta component contracts](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent/adaptation/flydelta)
- [Production-style FlyDelta host configuration](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/examples/agent-host-config-flydelta-full.json)
