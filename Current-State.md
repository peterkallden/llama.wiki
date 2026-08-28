# Current State

| Area | State |
| --- | --- |
| Core runtime | Implemented foundation with bounded turns and typed contracts |
| Reflective mode | Implemented and model-free contract coverage exists |
| Deliberate mode | Implemented with plan and review contracts |
| Research | Implemented bounded slice; broader model-backed assurance remains partial |
| Tool providers | Native provider plus functional MCP stdio/HTTP and bounded OpenAPI provider paths with host policy |
| OpenAPI | Functional filtered-operation provider with bounded HTTP execution; optional response-to-resource/dataset materialization and opt-in live smoke coverage |
| Dataset dataflow | Scoped dataset inventory, canonical `dataset://` references and provenance-preserving results/checkpoints are implemented; broader backend parity remains open |
| SQLite | Functional optional storage profile; used by Android example |
| Cozo | Functional optional memory/planning/data profile |
| Android | Functional development example, not a versioned release surface |
| Web | Functional example client/adapter over daemon HTTP/SSE |
| Sandbox | Local plus Docker/Podman, Kubernetes and optional LXC paths |
| Multimodal | In progress and capability-gated |
| Packaging | Development and selected Linux/Windows package workflows exist |

“Implemented” describes code presence and focused coverage, not universal
production readiness. See [Verification and Limitations](Verification-and-Limitations)
for environment-dependent evidence.
