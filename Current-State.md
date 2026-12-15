# Current State

| Area | State |
| --- | --- |
| Core runtime | Implemented foundation with bounded turns and typed contracts |
| Conversation context | Session/checkpoint persistence and adaptive projection; validated predecessor evidence can serve later turns through a transient view, with limited host freshness checks |
| Memory time semantics | Validity intervals, observation time and scoped supersession with current/history queries implemented |
| Model output dialects | Schema-aware flat DSL for tool calls, multi-step plans and reflection alongside JSON |
| Workflow orchestration | Scoped libraries, phase-reviewed development methods, grounded entry/decline, handled source limitations and durable candidate handoffs; review/recovery remain bounded |
| SemiOracle | Placement games, exact rational algebra and Target Hunt; bounded exact/focal search with separate historical guidance and domain-specific teaching eligibility |
| Reflective mode | Implemented and model-free contract coverage exists |
| Deliberate mode | Implemented with plan and review contracts |
| Research | Model source selection/assessment, shared context-sized extraction and durable text-byte progress; structured-record/cursor resumption and broad live assurance remain qualified |
| Tool providers | Native provider plus functional MCP stdio/HTTP and bounded OpenAPI provider paths with host policy |
| OpenAPI | Functional filtered-operation provider with bounded HTTP execution, response-to-resource/dataset materialization, and opt-in Eurostat/OpenAlex live smoke coverage |
| Dataset dataflow | Scoped dataset inventory, canonical `dataset://` references and provenance-preserving results/checkpoints are implemented; broader backend parity remains open |
| Project context graph | Cozo proposals now retain structured source revisions; authorized reads can report per-source currentness without verifying claim truth; legacy/unsupported sources stay unknown |
| Source analysis | Before/after repository observations, bounded per-file metadata, optional search/reference context and hierarchical symbols; index coverage remains unknown |
| Investigation | Current package v11, report workflow v12, idempotent acquisition pages, optional time scope and bounded review repair; live offset consistency and current model/UI verification remain open |
| Documents and visualizations | Frozen research reports, revisioned editor/import/review, saved dataset graphs and report figures; app-specific authority and CAS publication |
| Synthesis and review | Shared completion projection, persistent blocker checklist, scoped excerpt assessments and separately labelled unapproved drafts; paused and blocked outcomes stay unsuccessful |
| Outcome guidance | Shared posterior math with separate FlyDelta/SemiOracle histories, shadow default and qualified Deep selection; no established general compute/quality benefit |
| SQLite | Functional optional storage profile; used by Android example |
| Cozo | Functional optional memory/planning/data profile |
| Model residency and profiles | Local CLI/server-context plus explicit HTTP text generation; agent services stay local, HTTP capture/overlays/remote embeddings unsupported; phase routing remains open |
| Offline model adaptation | Shared SFT/DPO corpus projections, FlyDelta case admission and optional QLoRA helpers exist; DPO helper production-checkpoint validation and scheduled daemon dispatch remain open. |
| FlyDelta sideband learning | Existing bounded chain plus explicit positive-only concept admission and default-off C++ sensitivity proposals; neither creates behavioral credit, posterior updates or established model benefit by itself |
| Android | Embedded local GGUF or HTTPS generation, persistent SQLite resource/research state and shared bounded MCP acquisition; separate server web view. Starter assets are not yet installed/selectable; no standalone transports or general backend parity |
| Web | Analysis starting points, saved-report review progress, labelled unapproved drafts and explicit later-turn continuation through the existing HTTP/SSE adapter |
| Sandbox | Local plus Docker/Podman, Kubernetes and optional LXC paths |
| Multimodal | In progress and capability-gated |
| Packaging | Development and selected Linux/Windows package workflows exist |
| Tokenwise recirculation | Opt-in serial CPU PoC for Qwen2/Qwen3/Phi3; A-logit/B-KV schedule with correctness/proxy measurements on two small models, no automatic production/FlyDelta integration |

Reviewed against branch `kallden/agent-model-adaptation` at `8ff74d80ad`
(2026-12-15), covering 22 non-merge commits since `152654552`, the source for the
last broad update (`166a0e7`). The separate tool inventory update (`ee1dfca`) used
`851f817f2`; the current catalog still has 104 definitions in 23 name families.
This review traced documentation and selected production callers; it did not
rerun model smokes or establish new behavioral-quality/performance results.

The dated [2026-10-28 verification snapshot](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-flydelta-verification-2026-10-28.md)
applies to `bcf47549e`: 215 of 230 selected agent CTests passed, two failed and 13
skipped. Later localization, continuation, TFO and context changes are outside that
record. See [Verification and limitations](Verification-and-Limitations).

Recent source notes for method phases, prior-work reuse, synthesis/review, positive-only
concepts and sensitivity proposals describe prepared contracts/smokes without establishing
current execution/model results. CI/link/sanitizer fixes in this span are code changes,
not a new assurance run produced by this documentation review.

“Implemented” describes code presence and focused coverage, not universal
production readiness. See [Verification and Limitations](Verification-and-Limitations)
for environment-dependent evidence.

The recirculation README records 2026-11-21 contract and two-model CPU correctness
results, plus limited fixed-answer measurements. Those historical results are not a
current production or generalized quality claim. This review ran no build/model/device
smoke and adds no CI pass result for the packaging/portability fixes in this span.
