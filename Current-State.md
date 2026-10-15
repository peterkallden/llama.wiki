# Current State

| Area | State |
| --- | --- |
| Core runtime | Implemented foundation with bounded turns and typed contracts |
| Conversation context | Session turn/checkpoint persistence, validated semantic compaction and deterministic context composition implemented; persistence depends on resource backends |
| Memory time semantics | Validity intervals, observation time and scoped supersession with current/history queries implemented |
| Model output dialects | Schema-aware flat DSL for tool calls, multi-step plans and reflection alongside JSON |
| Workflow orchestration | Capability/context-gated graphs, bounded path search, starter methods and declared dataset/chunk continuations implemented |
| SemiOracle | Bounded placement-game and exact linear-algebra verification/search, with verified teaching and curated SFT/DPO ingress |
| Reflective mode | Implemented and model-free contract coverage exists |
| Deliberate mode | Implemented with plan and review contracts |
| Research | Implemented bounded slice; broader model-backed assurance remains partial |
| Tool providers | Native provider plus functional MCP stdio/HTTP and bounded OpenAPI provider paths with host policy |
| OpenAPI | Functional filtered-operation provider with bounded HTTP execution, response-to-resource/dataset materialization, and opt-in Eurostat/OpenAlex live smoke coverage |
| Dataset dataflow | Scoped dataset inventory, canonical `dataset://` references and provenance-preserving results/checkpoints are implemented; broader backend parity remains open |
| SQLite | Functional optional storage profile; used by Android example |
| Cozo | Functional optional memory/planning/data profile |
| Model residency and profiles | Functional bounded multi-model residency, daemon profile binding, session-safe contexts and CLI adapter overlays; server-context overlays and phase routing remain open. |
| Offline model adaptation | Shared SFT/DPO corpus projections, FlyDelta case admission and optional QLoRA helpers exist; DPO helper production-checkpoint validation and scheduled daemon dispatch remain open. |
| FlyDelta sideband learning | Experimental but production-bound bounded search, diagnostics-first execution, project-scoped candidate reuse and progress-only canary admission are implemented; automatic active promotion and activation remain disabled. |
| Android | Functional embedded daemon development host: one local model, SQLite memory/plans, ordered events, cancellation, resource import and HTTPS MCP; no standalone daemon transports/admin API, multi-model residency, sandbox or versioned release surface |
| Web | Functional example client/adapter over daemon HTTP/SSE |
| Sandbox | Local plus Docker/Podman, Kubernetes and optional LXC paths |
| Multimodal | In progress and capability-gated |
| Packaging | Development and selected Linux/Windows package workflows exist |

Reviewed against branch `kallden/agent-model-adaptation` at `e3c1f117e`
(2026-10-15), including relevant changes since the 2026-10-05 wiki update.
This review traced documentation and selected production callers; it did not
rerun model smokes or establish new behavioral-quality/performance results.

“Implemented” describes code presence and focused coverage, not universal
production readiness. See [Verification and Limitations](Verification-and-Limitations)
for environment-dependent evidence.
