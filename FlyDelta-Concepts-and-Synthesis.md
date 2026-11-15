# FlyDelta concepts and synthesis

A FlyDelta concept is a host-approved semantic behaviour represented by
verified contrast material, or explicit positive-only experimental material. It is neither a user prompt sent straight to a
vector builder nor a new model-training pipeline.

~~~mermaid
flowchart LR
    R[Compatible teaching relations] --> A[Teaching-material accumulator]
    A --> C[Concept capture: baseline, conditioned, control at anchor L]
    C --> T[Verified trajectories and semantic source]
    T --> B[Raw, trimmed or whitened candidate builder]
    B --> G[Immutable experimental graft direction]
    G --> S[Ordinary FlyDelta Bootstrap search]
~~~

Relations are grouped by teaching key, behaviour key and the full execution
compatibility identity: model, tokenizer, template, capture layout, context,
scope and verifier. For the ordinary contrast/prototype path, relation-ready material is not enough for synthesis: the
host must first obtain matched baseline, conditioned and control trajectories.

The ConceptSpec identifies the concept and immutable extraction run, then
binds procedure/verifier references, model/tokenizer/template/layout
fingerprints, scope and redaction attestation. In the ordinary contrast/prototype path every conditioned trajectory
must have host verification. Multi-layer regions require a persisted local
anchor; otherwise capture fails closed.

## Semantic sources and bounded frontier

The builder emits raw, trimmed or diagonal-whitened rank-one candidates marked
`experimental_only`. It supports three semantic sources:

| Source | Construction | Limit |
| --- | --- | --- |
| `control_residualized` | `(conditioned - baseline) - (control - baseline)` from matched captures | Existing contrast-repair path |
| `positive_prototype` | Independently host-verified conditioned captures compared with verified neutral/control captures | Task anchors may differ, but execution identity must match |
| `negative_repulsion` | `control - negative` from a separately verified, host-labelled undesired capture | Basis support only; never a standalone rank-one frontier candidate |

The ordinary contrast synthesis frontier contains at most the first raw
`control_residualized` and first raw `positive_prototype` candidate. Each
receives a separate ordinary FlyDelta search job so the strategies are
compared serially rather than mixed into one untraceable experiment.

The graft changes WHAT while preserving the local WHERE anchor and
BootstrapZoom HOW-MUCH state. It still needs ordinary model controls, verifier
evidence and lifecycle review, and grants no evidence rank, learning credit or
promotion by itself.

## Positive-only experimental proposal

A schema-v2 user-concept relation can explicitly set `positive_only: true`, with real
conditioned input, task, grounding/evidence and future verifier references. Extraction
baseline/control/contrast fields must be absent. This is a separate material group, not
a way to ignore missing controls in the ordinary contrast builder.

At least three distinct relations/captures are required. Capture records teacher-forced,
unsteered generation-boundary representations, without an invented negative arm or sampled
behavioral success. Duplicate source-message fingerprints, task identities and captures
are rejected even when their resource IDs differ. Execution/scope/layer identities must match.

For normalized samples `u_i`, trim by alignment and normalize the retained mean:

$$u_i=x_i/\lVert x_i\rVert_2,\qquad d=\frac{\sum_{i\in R}u_i}{\lVert\sum_{i\in R}u_i\rVert_2}.$$

Diagnostics retain counts, untrimmed resultant norm, alignment median/MAD and minimum cosine
over full leave-one-out reconstructions. Defaults require norm at least 0.25, median alignment
0.5 and stability 0.8. These are configurable geometry thresholds, not correctness probabilities.

Candidates remain `experimental_only` and `learning_eligible: false`. Geometry may reflect
shared background activity. Capture/synthesis create no intervention outcome or posterior
update. Later experiments still require real baseline, Oracle and ordinary search/rank gates.
Automatic selection is contrast-first: absent/incomplete contrast may permit positive-only,
but explicit rejection blocks fallback. Rejections persist by material revision/verifier;
changed material requires host reassessment. Explicit selection remains available. See
[Configuration](FlyDelta-Configuration) for reference-bound `flydelta.admit_concept` admission.

## Explicit localization across layers

The ordinary graft remains localized to its durable anchor. A separate host-scheduled
challenge can freeze the originating search state, direction, authorized layer list,
capture ceiling and alignment threshold. It reuses the same approved relations and
captures baseline/conditioned/control independently at each requested layer.

```mermaid
flowchart TD
    A[Approved relation group and origin search state] --> B[Bounded capture at each authorized layer]
    B --> C[Per-layer readiness and representation scan]
    C --> D[Layer-specific synthesis realizations]
    D --> E[Immutable family manifest with scan and origin]
    E --> F[Ordinary Whirlpool restricted to actual realizations]
    F --> G[Diagnostic challenge or host-verified relocalization]
```

Readiness requires distinct compatible relations per layer. The scan records signal and
alignment, including unusable signal; this is not a behavioral verdict. Synthesis groups
matching strategy/estimator realizations in a family manifest. Whirlpool uses only each
layer's own direction. If the old anchor was filtered out, the nearest eligible layer
supplies its initial prior. No cross-layer vector equivalence is assumed.

The existing execution journal reserves capture rows before inference and indexes completed
trajectories by material/relation/layer, permitting bounded recovery. Interrupted unpublished
inference may repeat and remains counted as physical consumption. The concept smoke's
`--localization-layers L1,L2,...` exercises this explicit path through the production queue.
The 2026-10-28 verification record predates localization and cannot verify this addition.

Source: [FlyDelta design](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-flydelta.md).
