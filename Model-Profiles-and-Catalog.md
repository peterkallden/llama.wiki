# Model profiles and catalog

> **Status:** catalog parsing, validation, profile resolution and a
> host-neutral cache-admission contract are implemented. They establish the
> identity and safety rules for future routing; the serving loader still uses
> the configured primary generation model and optional embedding model.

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
    S --> K[Profile cache key]
    K --> L[Future serving loader]
```

## What a profile owns

A catalog distinguishes generation and embedding bases. A base defines its
backend, model path, optional multimodal projector and whether it is normally
resident or lazy. Paths are resolved relative to the catalog file so that a
catalog is portable as a unit.

A generation profile selects one base and may declare up to eight ordered,
unique overlays with positive bounded scales. It also carries its context size
and loading preference. The catalog can name a default profile and the
embedding model, limit concurrently loaded generation models and choose LRU
eviction.

This is important because adapter order, tokenizer, chat template, multimodal
projector and context size all affect what a loaded model instance means. A
profile is therefore an identity, not merely a convenient label.

## Cache isolation and turn pinning

The cache key contains the base model, tokenizer, chat template, projector,
context window, and every overlay identity and scale. Cache admission tracks
active turns and LRU eligibility, and tells the loader which inactive entries
may be evicted. It never owns a raw model pointer itself.

The intended runtime rule is to resolve and pin a session's profile for the
duration of a turn. An eviction cannot remove an entry with active turns, and
two profiles that differ in any model-shaping value cannot share a cache key.
This avoids accidental cross-session reuse when profiles or adapters differ.

## Relation to the current model topology

| Capability | Current state |
| --- | --- |
| One primary generation model plus optional embedding model | Available |
| Named bases, profiles and defaults | Parsed and validated |
| Resolve `model.profile` into a selection | Available as a host configuration contract |
| Cache identity/admission for profile-shaped models | Contract available |
| Load the resolved profile in the live serving loader | Not yet wired |
| Route phases or sessions to different resident/lazy models | Future work |
| Apply an active adaptation adapter as a serving overlay | Future work |

The result is intentionally conservative: configuration can describe the
future topology now, but it must not make a reader believe that a profile name
already starts another model or changes a live session. The current host
remains the authority that chooses any future routing policy.

Model adaptation uses profiles as the activation boundary for verified
adapters. See [Model adaptation](Model-Adaptation) for the lifecycle from
evidence through evaluation to an explicitly activated overlay, and [Model
roles and topology](Model-Roles-and-Topology) for the larger architectural
direction.

## Source anchors

- [`common/agent/runtime/model-catalog.h`](https://github.com/peterkallden/llama/blob/master/common/agent/runtime/model-catalog.h)
- [`common/agent/runtime/model-profile.h`](https://github.com/peterkallden/llama/blob/master/common/agent/runtime/model-profile.h)
- [`common/agent/runtime/model-profile-cache.h`](https://github.com/peterkallden/llama/blob/master/common/agent/runtime/model-profile-cache.h)
- [`docs/examples/agent-host-config-model-catalog.json`](https://github.com/peterkallden/llama/blob/master/docs/examples/agent-host-config-model-catalog.json)
