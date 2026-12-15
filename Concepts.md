# Concepts

This page defines the vocabulary used throughout the llama-agent wiki.

| Concept | Meaning |
| --- | --- |
| Host | The platform-owned integration layer responsible for lifecycle, credentials, resources, transport and authority. |
| Runtime | The portable agent engine that owns turns, thinking phases, planning, tool semantics and events. |
| Turn | One bounded unit of agent work, including inference, optional actions and a terminal result or continuation checkpoint. |
| Session | A host-managed conversation and execution context. Turns are serialized within a session lane. |
| Cognitive mode | Turn-local activity (`frame`, `execute`, `reflect`, `explore`), separate from thinking policy and route authority. |
| Conversation checkpoint | Validated summary revision bound to immutable source turns in the scoped resource store. |
| Model-facing DSL | Flat schema-aware output codec that reconstructs canonical tool calls and plans before host validation. |
| Tool view | The resolved, immutable set of tools and capabilities exposed to a runtime instance. |
| Resource | A host-authorized input, derived artifact or reference with bounded reads and provenance. |
| Plan | Structured, scope-aware work state used by deliberate and research flows. |
| Thinking mode | The selected execution style, such as chat, reflective, deliberate or research. |
| Continuation | A bounded hand-off of working state when context pressure or a deadline prevents completion in one slice. |
| Transport | A protocol adapter for commands and events. It does not define agent semantics. |
| Project context graph | Revisioned proposed relationships, descriptions and source references; separate from verified evidence or live code structure. |
| Method library | Host/namespace/project-scoped immutable package definitions, instantiated into caller-owned tasks. |
| Result contract | Step-bound interpreted requirements checked against actual operation, output and answer evidence. |
| Investigation case | Revisioned retained sources, statements, events, hypotheses and explicit analyst decisions. |
| Evidence snapshot | Frozen source/result view used to compose and reopen an exact report revision. |
| HTTP inference profile | Remote text generation configuration; tool/data authority remains on the agent host. |
| Method phase | Persisted dependency-ordered work need, assessed separately from individual operation receipts. |
| Synthesis state | Shared host projection of work completion, evidence quality and partial-answer obligations. |
| Review checklist | Persistent blocking issues, advisory notes and scoped excerpt assessments. |
| Unverified draft | Separately labelled display artifact from unsuccessful review, excluded from accepted conversation history. |
| Prior-work checkpoint | Version/fingerprint-bound predecessor context for a new authorized turn and successor plan. |
| Source currentness | Bounded comparison of a submitted source revision with the authorized host's current source; distinct from claim truth and complete coverage. |
| Recirculation pass | Experimental same-token A/rewind/B sequence that reads out A logits and retains B's patched KV for later tokens. |

The important distinction is authority: the model can propose a tool call, but
only the host-resolved tool view can authorize and execute it.

## Learning and adaptation vocabulary

These concepts describe the host-controlled path from bounded turn evidence to
either an optional offline adapter or a bounded experimental FlyDelta
sideband. They are separate from ordinary memory and procedure
reuse; none of them lets a model train or activate itself during a turn.

| Concept | Meaning |
| --- | --- |
| Learning observation | A bounded, host-produced record of a qualifying signal and its scope/evidence; it is not training data. |
| Learning transaction | A durable, deduplicated link between observation, scope, provider/tool provenance and outcome. |
| Cause classification | Host reasoning that distinguishes suspected model behaviour from policy, binding, schema, transport, provider, knowledge or evidence faults. |
| Verification | The host's confidence/status for an observation or recovery; model output cannot certify itself. |
| Learning case | The bounded bridge from evidence to possible training material, with draft, redacted, approved and revoked states. |
| Redaction attestation | Provenance for how case content was redacted. An assertion is not a claim that a PII detector has proved safety. |
| Training candidate | An approved, scoped and potentially generalizable behaviour candidate. It is not a memory candidate and is not automatically included in training. |
| Candidate promotion | Explicit approval to move a candidate toward a corpus revision. |
| Corpus revision | A deterministic, hash-bound set of approved candidates with provenance, splits, held-out exclusions and redaction evidence. |
| Corpus view | A deterministic filtered view of the shared corpus, for example by learning domain, tool family or provider kind. |
| SFT / DPO projection | Approved prompt/target demonstrations or same-context chosen/rejected preferences from the shared corpus. |
| SemiOracle | Host verifier for bounded declared rule domains, with proof-linked state transitions and separate teaching/curation gates. |
| Training job/result | The immutable external-worker contract and its returned artifact metadata. A successful result is still unevaluated. |
| Adapter manifest and registry | Verified artifact identity, compatibility and lifecycle state: candidate, canary, active, retired or rejected. |
| Evaluation fixture/report | The immutable baseline/candidate comparison input and its result. Promotion requires intended-behaviour, retention and agent-regression gates. |
| Learning-domain policy | Collection filter for planning, tool use, research, procedure learning and tool families. It is not an execution permission. |
| Blueprint source revision | Immutable package/version provenance used to decline a stale reusable blueprint before selection/resume. |
| Outcome guidance | Domain-specific historical search advice using shared posterior math; shadow predictions and selection authority are separate. |
| Progress anchor | Reconstructible experimental intervention with compatible objective and known goal-preservation coverage, not a promoted sideband. |
| Dose calibration | Site/runtime-bound unsteered reference norms used to express requested/applied intervention size. |
| Layer realization | A concept direction captured and synthesized at one layer, retained in an experimental localization family. |
| Positive-only concept material | Distinct experimental positive captures with geometry admission and no behavioral/training credit. |
| Sensitivity proposal | Optional bounded coefficient candidate derived from matched local margin probes, not an Oracle verdict. |

See [Learning and Behavioral Reuse](Learning-and-Behavioral-Reuse), [Model
Adaptation](Model-Adaptation), and [Training Model Adapters](Training-Model-Adapters)
for lifecycle, policy and operator detail.
