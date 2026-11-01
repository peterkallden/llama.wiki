# Current State

| Area | State |
| --- | --- |
| Core runtime | Implemented foundation with bounded turns and typed contracts |
| Conversation context | Session/checkpoint persistence and semantic compaction plus allocation from fitted per-slot capacity; optional history/graph/inventory projections are bounded separately from mandatory admission |
| Memory time semantics | Validity intervals, observation time and scoped supersession with current/history queries implemented |
| Model output dialects | Schema-aware flat DSL for tool calls, multi-step plans and reflection alongside JSON |
| Workflow orchestration | Scoped immutable method libraries, standalone blueprints, phase-mapped graphs, declared continuations and mode preferences; newest repair/result-contract paths retain explicit verification gaps |
| SemiOracle | Placement games, exact rational algebra and Target Hunt; bounded exact/focal search with separate historical guidance and domain-specific teaching eligibility |
| Reflective mode | Implemented and model-free contract coverage exists |
| Deliberate mode | Implemented with plan and review contracts |
| Research | Implemented bounded slice; broader model-backed assurance remains partial |
| Tool providers | Native provider plus functional MCP stdio/HTTP and bounded OpenAPI provider paths with host policy |
| OpenAPI | Functional filtered-operation provider with bounded HTTP execution, response-to-resource/dataset materialization, and opt-in Eurostat/OpenAlex live smoke coverage |
| Dataset dataflow | Scoped dataset inventory, canonical `dataset://` references and provenance-preserving results/checkpoints are implemented; broader backend parity remains open |
| Project context graph | Cozo project-scoped proposals, stable relation/assertion history, descriptions, source follow-up and bounded planning projection; freshness remains unverified |
| Source analysis | Clangd symbols/references/calls and bounded impact, with text fallback and source-bound development receipts; asynchronous index coverage remains unknown |
| Investigation | Revisioned mixed-source cases, explicit log mappings, analyst association decisions and frozen reports; v5 phase graphs and full mixed-source model quality require further verification |
| Documents and visualizations | Frozen research reports, revisioned editor/import/review, saved dataset graphs and report figures; app-specific authority and CAS publication |
| Outcome guidance | Shared posterior math with separate FlyDelta/SemiOracle histories, shadow default and qualified Deep selection; no established general compute/quality benefit |
| SQLite | Functional optional storage profile; used by Android example |
| Cozo | Functional optional memory/planning/data profile |
| Model residency and profiles | Functional bounded multi-model residency, daemon profile binding, session-safe contexts and CLI adapter overlays; server-context overlays and phase routing remain open. |
| Offline model adaptation | Shared SFT/DPO corpus projections, FlyDelta case admission and optional QLoRA helpers exist; DPO helper production-checkpoint validation and scheduled daemon dispatch remain open. |
| FlyDelta sideband learning | Bounded phase chain, partial-progress anchors, calibrated coordinate/TFO dosing, layer-specific concept localization and durable recovery contracts; current behavioral benefit and later restart/model scenarios remain unproven |
| Android | Functional embedded daemon development host: one local model, SQLite memory/plans, ordered events, cancellation, resource import and HTTPS MCP; no standalone daemon transports/admin API, multi-model residency, sandbox or versioned release surface |
| Web | Functional example client/adapter over daemon HTTP/SSE |
| Sandbox | Local plus Docker/Podman, Kubernetes and optional LXC paths |
| Multimodal | In progress and capability-gated |
| Packaging | Development and selected Linux/Windows package workflows exist |

Reviewed against branch `kallden/agent-model-adaptation` at `2a1fa2098`
(2026-11-01), covering 201 non-merge commits after `e3c1f117e`, the source revision
used for wiki commit `c99863e` (2026-10-15).
This review traced documentation and selected production callers; it did not
rerun model smokes or establish new behavioral-quality/performance results.

The dated [2026-10-28 verification snapshot](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-flydelta-verification-2026-10-28.md)
applies to `bcf47549e`: 215 of 230 selected agent CTests passed, two failed and 13
skipped. Later localization, continuation, TFO and context changes are outside that
record. See [Verification and limitations](Verification-and-Limitations).

“Implemented” describes code presence and focused coverage, not universal
production readiness. See [Verification and Limitations](Verification-and-Limitations)
for environment-dependent evidence.
