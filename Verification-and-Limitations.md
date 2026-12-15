# Verification and limitations

The current assurance record describes a conditional beta scope. Many core
contracts, lifecycle paths, authority checks, resource boundaries and
protocol tests are model-free and covered by CTest or focused smokes.

Evidence is still qualified by environment:

- Linux and model-backed Qwen/Nomic coverage require their own environments.
- Docker tests are skipped when the daemon is unavailable.
- OpenAPI live integration coverage is opt-in and depends on external network
  access; local contract/catalog/HTTP tests are the deterministic evidence.
- Model-backed, multimodal, semantic-indexing and long-running stability work
  are separate from deterministic contract assurance.
- A built target is not evidence that its executable test passed.

Use [`Agent Assurance`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-assurance.md) as the source of truth
for dates, commits, test counts and exit decisions.

## Recent branch evidence and gaps

The 2026-12-15 wiki review reads source through `8ff74d80ad`; it runs no build, model,
browser or functional smoke. Current documentation includes both historical results
and authored checks, so dates and revisions matter:

| Source record | What it establishes | Remaining limit |
| --- | --- | --- |
| [Workflow grounding, 2026-10-16](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-workflow-grounding.md#validation-record-2026-10-16) | Direct model-free executables and existing MCP data/API calls | No live workflow-mode/handoff/claim-enforcement proof from those MCP calls. |
| [Investigation, 2026-10-25](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-investigation.md#verification-recorded-on-2026-10-25) | Focused contracts and a separate retained Elasticsearch case/report restart/browser path | Identity-analysis model scenario remained unsuccessful; later v5 methods explicitly await verification. |
| [FlyDelta, 2026-10-28 at bcf47549e](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-flydelta-verification-2026-10-28.md) | Full Vulkan/Cozo build; 215 passed, 2 failed, 13 skipped of 230 selected CTests; physical neutral A/B and cvec batch paths | Loop/reflection and closed-plan tests failed; synthesis/repair model checks failed or stopped; no completed dose comparison. |
| [Host repair/result contracts](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-host-verification-and-repair.md) | Current declarations, callers and authored contract cases | The source update records no compile/test run for that change. |

Later code has layer-local concept capture, restored continuation, calibrated TFO and
adaptive context allocation beyond the FlyDelta snapshot. Historical passes cannot certify
those additions. A test's source presence, trace-enabled process exit or successful
tool execution must not be reported as semantic task success or learned model improvement.

The current span additionally adds HTTP generation, phase methods, prior-work evidence
reuse, text progress, file watching, synthesis/review delivery, positive-only concepts and
coefficient sensitivity. Their source notes distinguish prepared fixtures and model-free
integration from live results. No compilation, CTest, browser or model run is performed
for this wiki update. Documentation links, examples and patch consistency are checked
separately; those checks cannot certify runtime behavior or remote provider availability.

## Recirculation evidence and device follow-up

The new [recirculation PoC record](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/pocs/agent/recirculation/README.md#findings-and-verification-2026-11-21)
reports 3/3 contracts and 128-token CPU correctness runs for two named Qwen models;
Phi3 hooks were not model-verified. Small authored-case margins/preference counts do not
establish general quality, real agent reflection savings or serving suitability.
Android profile/session/resource recovery and current source-currentness/context flows
retain their own intended device, provider and caller-policy verification requirements.

## How to interpret the status

Verification is strongest where contracts can be tested without a model or an
external service: parsing, scope, policy, lifecycle, bounded execution and
protocol semantics. A successful model-backed smoke adds useful evidence, but
does not replace those deterministic boundary checks. Conversely, a completed
build is not a passing runtime test.

Before using a feature in production, compare the target deployment with the
assurance environment: platform, model/backend, persistent store, sandbox,
network exposure and external provider. Treat any difference as a qualification
to validate rather than an implied compatibility guarantee.
