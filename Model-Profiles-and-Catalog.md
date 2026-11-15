# Model profiles and catalog

> **Status:** catalog resolution, bounded multi-model residency and daemon
> binding are implemented for generation profiles. The CLI backend can apply
> approved adapter overlays; server-context currently rejects them explicitly.
> Phase-specific policy routing and production adapter training remain future
> work.

The catalog gives names to model bases and profiles. A profile turns one of
those names into a complete, cache-safe model selection: a generation base,
optional ordered adapter overlays, context size and loading preference. It
keeps a future multi-model topology explicit instead of overloading a single
`model.path` setting with hidden choices.

```mermaid
flowchart LR
    H[Host configuration] --> C[Model catalog]
    C --> B[Named model bases]
    C --> P[Named profiles]
    P --> S[Resolved selection]
    S --> R[Process-wide residency manager]
    R --> K[Profile cache key and pin]
    R --> L[CLI, server-context or HTTP loader]
    L --> T[Session-owned context and KV state]
```

## What a profile owns

A catalog distinguishes generation and embedding bases. A base defines its
backend, model path, optional multimodal projector and whether it is normally
resident or lazy. Paths are resolved relative to the catalog file so that a
catalog is portable as a unit.

An HTTP generation base instead declares a server endpoint, model ID, environment-token
reference, timeouts and capability flags. It has an explicit profile context capacity;
there is no local GGUF/KV allocation or exact remote tokenizer promise. See [HTTP inference](HTTP-Inference).

A generation profile selects one base and may declare up to eight ordered,
unique overlays with positive bounded scales. It also carries its context size
and loading preference. The catalog can name a default profile and the
embedding model, limit concurrently loaded generation models and choose LRU
eviction.

This is important because adapter order, tokenizer, chat template, multimodal
projector and context size all affect what a loaded model instance means. A
profile is therefore an identity, not merely a convenient label.

## Residency, cache isolation and turn pinning

The cache key contains the base model, tokenizer, chat template, projector,
context window, load settings, and every overlay identity and scale. The
process-wide residency manager owns the loaded backend handles, tracks active
turns and LRU eligibility, and performs load/eviction outside its scheduler
lock. A failed load releases its reservation and leaves the previous active
profile unchanged.

The daemon resolves the host-selected profile, acquires and pins it for the
whole turn, acquires inference capacity, then creates or reuses that session's
compatible inference context. It releases inference capacity before unpinning
the resident profile. An eviction cannot remove an active, loading or
cleanup-pending profile; if every profile is pinned, the turn waits or gets an
observable capacity error.

Loaded model state may be shared for a compatible load identity. Inference
contexts, conversation state and KV cache are never shared across sessions or
profile identities. Changing a profile, adapter set, tokenizer, template or
context size recreates the context rather than reusing KV state.

`resident` and `lazy` are host policy labels: both load on first use under the
current hard profile-count limit, while `resident` expresses the intention to
keep the model warm between turns. The initial limit is
`max_loaded_generation_models` with LRU eviction; byte and GPU-memory budgets
remain later work.

## Backends and adapter overlays

| Backend | Resident resource | Current adapter rule |
| --- | --- | --- |
| `cli` | `llama_model`, templates and approved overlays | Active manifests are verified below the host adapter root, loaded as llama.cpp LoRA objects and applied to each generation context. |
| `server-context` | One server-context host per load identity | Adapter overlays are rejected until the backend has an equivalent hook. |
| `http` | Host-owned endpoint/profile configuration | Text generation and declared schema/native tools; no local overlays, embeddings or FlyDelta hooks. |

The host never falls back silently to an adapter-free profile or another
backend. A model cannot name a profile, model path, adapter or residency limit.

## Relation to the current model topology

| Capability | Current state |
| --- | --- |
| One primary generation model plus optional embedding model | Available |
| Named bases, profiles and defaults | Parsed and validated |
| Resolve and bind a host-selected profile to a daemon turn | Available |
| Multiple loaded profiles with pinning and LRU eviction | Available |
| CLI model loader and session-context binding | Available |
| Active adaptation adapter as a CLI serving overlay | Available |
| Adapter overlays through server-context | Explicitly unsupported |
| Explicit remote text generation profile | Available through HTTP; agent services remain local |
| Host policy that maps planning/research/final phases differently | Future work |

The result remains intentionally conservative: a profile is chosen by host
configuration and authenticated/session context, not by a client-supplied
path or model output. Legacy `model.path` is still the explicit single-model
fallback when no catalog profiles are configured; it is not consulted after a
catalog profile has been selected. Catalog, profile, model-path and loader
setting changes require a restart because resident handles and session
contexts cannot be swapped beneath an active daemon.

Model adaptation uses profiles as the activation boundary for verified
adapters. See [Model adaptation](Model-Adaptation) for the lifecycle from
evidence through evaluation to an explicitly activated overlay, and [Model
roles and topology](Model-Roles-and-Topology) for the larger architectural
direction.

For a combined operator example covering catalog, selected profile, adaptation
collection policy and the adapted-profile boundary, see [Training model
adapters](Training-Model-Adapters).

## Source anchors

- [`common/agent/runtime/model-catalog.h`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/runtime/model-catalog.h)
- [`common/agent/runtime/model-profile.h`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/runtime/model-profile.h)
- [`common/agent/runtime/model-profile-cache.h`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/runtime/model-profile-cache.h)
- [`tools/agent/runtime/agent-model-residency.h`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/runtime/agent-model-residency.h)
- [`docs/agent/agent-model-residency.md`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-model-residency.md)
- [`docs/examples/agent-host-config-model-catalog.json`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/examples/agent-host-config-model-catalog.json)
