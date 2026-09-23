# FlyDelta concepts and synthesis

A FlyDelta concept is a host-approved semantic behaviour represented by
verified contrast material. It is neither a user prompt sent straight to a
vector builder nor a new model-training pipeline.

~~~mermaid
flowchart LR
    R[Compatible teaching relations] --> A[Teaching-material accumulator]
    A --> C[Concept capture: baseline, conditioned, control at anchor L]
    C --> T[Control-residualised trajectories]
    T --> B[Rank-one concept candidate builder]
    B --> G[Immutable experimental graft direction]
    G --> S[Ordinary FlyDelta Bootstrap search]
~~~

Relations are grouped by teaching key, behaviour key and the full execution
compatibility identity: model, tokenizer, template, capture layout, context,
scope and verifier. Relation-ready material is not enough for synthesis: the
host must first obtain matched baseline, conditioned and control trajectories.

The ConceptSpec identifies the concept and immutable extraction run, then
binds procedure/verifier references, model/tokenizer/template/layout
fingerprints, scope and redaction attestation. Every conditioned trajectory
must have host verification. Multi-layer regions require a persisted local
anchor; otherwise capture fails closed.

The builder emits raw, trimmed or diagonal-whitened rank-one candidates marked
`origin=host_taught_extracted` and `experimental_only`. The graft changes
WHAT while preserving the local WHERE anchor and BootstrapZoom HOW-MUCH state.
It still needs ordinary model controls, verifier evidence and lifecycle review,
and grants no evidence rank, learning credit or promotion by itself.

Source: [FlyDelta design](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-flydelta.md).
