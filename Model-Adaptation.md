# Model adaptation

> **Status:** contracts for the evidence ledger, candidate qualification,
> deterministic corpus building, worker queue, artifact verification and
> evaluation are implemented or actively being assembled. This is not in-turn
> training and it does not automatically promote or activate an adapter. The
> repository now supplies an external QLoRA-SFT reference trainer; production
> capacity, corpus review and evaluation remain operator responsibilities.

Model adaptation is the deliberately slow escalation path for a repeated,
verified model-behaviour problem. It lets the host collect bounded evidence,
curate approved learning cases, evaluate a separately produced adapter and
then let an operator decide whether it may be used. It is distinct from memory,
procedures and blueprints: those improve what the current model can be told;
adaptation is considered only when that is no longer enough.

```mermaid
flowchart LR
    T[Completed turn] --> O[Bounded observation]
    O --> M[Memory, procedure or blueprint]
    O --> X[Learning transaction]
    X --> Q[Qualification]
    Q --> C[Approved candidate]
    C --> D[Deterministic corpus revision]
    D --> W[External training worker]
    W --> E[Evaluation gates]
    E --> R[Verified adapter registry]
    R --> P[Explicit activation as profile overlay]
```

## The governing rule

The model may produce output and evidence, but it cannot decide that it should
be trained, choose training data, activate an adapter, or alter the host's
model route. Those are host and operator decisions outside the serving turn.

| Observed need | Preferred destination |
| --- | --- |
| A fact, preference or project-specific context | Memory or a resource |
| A repeatable method | Procedure or blueprint |
| Missing tool capability or a broken integration | Host configuration or code |
| Repeated, verified model behaviour after the above have failed | Adaptation candidate |

This keeps a normal successful turn from silently becoming training data. It
also prevents a policy, network, schema or provider failure from being
misdiagnosed as a problem that an adapter should learn around.

## Evidence is sparse, scoped and host owned

Collection is disabled by default. When explicitly enabled, the host records
small learning transactions rather than raw conversation transcripts. A
transaction joins a turn's bounded evidence with its authority, project or
namespace scope, provider/tool identity and outcome. The useful signals are
currently `tool_failure`, `successful_recovery` and `user_correction`.

The in-progress domain policy narrows collection further. It can allow or deny
adaptation collection for planning, tool use, research and procedure learning,
with more specific overrides by tool family. The policy is derived from the
logical tool name, so native, MCP and OpenAPI tools follow the same rule. It is
a collection policy, not an execution permission and not a way for a tool to
grant itself authority.

The host can also designate stable model-facing tool contracts. A repeated
failure against such a contract may be considered model behaviour; failures at
the binding, policy, transport or provider boundary remain operational evidence
and should normally lead to repair of the host or integration.

## From evidence to a bounded learning case

A learning transaction is not automatically a training example. Candidate
qualification checks repeated evidence, scope, provenance and cause. It must
separate a suspected `model_behavior` from a missing permission, unavailable
resource, malformed schema, provider failure or missing project knowledge.

An approved candidate then produces a curated prompt and target. This is the
redaction boundary: raw tool output, reflections, credentials, headers, full
diagnostics, scratch material and uploaded resources are excluded unless a host
policy intentionally permits a bounded representation. A caller's assertion
that content was redacted is recorded as provenance, not treated as a PII
detector.

Corpus construction is deterministic. A revision records candidate IDs,
evidence and policy identities, redaction attestation, hashes, held-out
exclusions, deterministic splits and bounded host-selected replay. Its
inspection and JSONL export paths are byte-bounded, so a curator can review a
revision without asking the serving runtime to replay a past conversation.

## Training is outside the daemon and request lane

The daemon writes durable work descriptions; an external worker consumes them
through an atomic file queue with `pending`, `running`, `succeeded`,
`failed` and `cancelled` states. Lease recovery and bounded job metadata
make an interrupted worker visible rather than ambiguous.

The built-in `fake-sft` worker remains a deterministic lifecycle test and does
not produce a loadable adapter. A separately configured external trainer can
now run the supplied QLoRA-SFT helper: it uses a local Hugging Face checkpoint,
CUDA, Transformers, PEFT and bitsandbytes to train a LoRA adapter, then
converts it to an F16 GGUF overlay. The worker still runs outside the daemon,
uses a bounded atomic queue and never receives raw corpus text on its command
line. See [Training model adapters](Training-Model-Adapters) for prerequisites,
commands and the complete review/activation sequence.

## FlyDelta is a separate nearline experiment path

FlyDelta shares host-owned evidence and review principles, but does not build a
training corpus or update adapter weights. It searches bounded, reversible
activation-steering directions and keeps immutable experimental sideband
artifacts for repeatability and review. Its daemon chain is asynchronous and
callback-gated. It can reuse a compatible project candidate as a bounded
challenger and, in explicitly configured policy mode, admit a progress-only
first canary; neither operation activates a sideband or replaces the adapter
lifecycle.

Use FlyDelta for a narrow, host-verifiable behavioural contrast. Use the
offline QLoRA/LoRA path when the problem is broad, repeated and warrants a
curated corpus plus external training. See [FlyDelta sideband learning](FlyDelta-Sideband-Learning)
and [FlyDelta reuse and canary](FlyDelta-Reuse-and-Canary).

## Shared SFT and DPO projections

The approved candidate/corpus path now supports both SFT (`input`, `target`)
and DPO (`prompt`, `chosen`, `rejected`). DPO requires a genuine same-context
contrast with rejected-response and verifier provenance; recovery alone does
not provide a preference pair. Objective and trainer kind are bound to job
identity and checked against the corpus manifest.

`common_flydelta_admit_training_cases()` bridges resolved FlyDelta relations,
evidence, approved learning cases and transactions into this existing path.
It checks host approval, provenance links, independent task fingerprints and
consistent model/tokenizer/template/behavior/Oracle identities. The default
minimum is three independent relations. Corpus splits group related cases by
`split_group_key`, otherwise teaching key and then behavior key. With fewer
than three independent groups, all rows are explicitly train-only and confer
no held-out validation claim.

SemiOracle adds a separate host-verified demonstration source. SFT requires
curator approval, redaction and persisted proof. Host-verified DPO pairs need
an explicit offline corpus-policy opt-in. These cases do not fabricate model
occurrences or verified recoveries and do not satisfy the usual nearline
auto-training gate. See [SemiOracle](SemiOracle).

## Dispatch mode is a host API choice

The adaptation orchestrator defaults to `dispatch_mode=offline`. `nearline`
enables a threshold over a supplied batch of qualified, approved candidates;
the full batch/group must qualify. This setting is currently host C++ config,
not a JSON/CLI switch. Both modes enqueue and consume the same worker
synchronously in the current orchestrator. Here offline means the direct
path without the nearline threshold, not a deferred background scheduler.
Automatic daemon-side relation resolution and scheduled adapter dispatch remain
separate work. FlyDelta's dedicated bounded worker lane is a different system.

## Adapter evaluation and promotion

An artifact first enters the registry only with a verified manifest. Paths are
bounded and symlink-safe, and the artifact is checked against a SHA-256
identity. Evaluation binds the adapter and corpus hashes, base-model
fingerprint, baseline and candidate profiles, and suite revision.

```mermaid
stateDiagram-v2
    [*] --> candidate
    candidate --> evaluation: verified artifact
    evaluation --> rejected: any gate fails
    evaluation --> canary: all gates pass
    canary --> active: explicit operator activation
    active --> retired: explicit retirement
    canary --> retired: decision not to serve
```

The host-owned evaluation runner executes the same immutable fixture against
both baseline and candidate profiles. It checks that their turn counts are
comparable and records intervention counts for both. The gates cover intended
behaviour, retention of existing behaviour, and agent-level regression; tool
interventions remain diagnostic evidence, not a promotion shortcut. A real
held-out/replay/agent suite still needs to be connected to that runner.

There is deliberately no automatic promotion from a training result to an
active adapter. An explicit candidate-promotion decision, canary staging and
manual activation remain required.

## Privacy, authority and persistence

Adaptation follows the same host-owned authority model as tools and resources.
Evidence remains bounded to its project or namespace; capture, storage backend
and any export are explicit configuration. The lifecycle ledger is append-only
and records state changes for candidates, corpus revisions, training jobs,
results and adapters.

The persistence factory supports in-memory, Cozo, SQLite and JSONL backends.
`auto` prefers the richer available structured backend (Cozo, then SQLite);
an explicitly requested backend that is not compiled in fails rather than
quietly changing semantics. See [Persistence](Persistence)
for the broader backend trade-offs.

## Connection to model profiles

An active adapter is an overlay selected through a model profile; it is not a
mutation of the base model's files. The profile and cache identity include the
ordered overlays and their scales so a turn cannot accidentally reuse a model
instance prepared for another adapter set. The CLI loader resolves only active
verified manifests under the configured adapter root and applies them to each
generation context. Server-context rejects a non-empty overlay list rather
than silently dropping it. See [Model profiles and catalog](Model-Profiles-and-Catalog).

## What this does not promise yet

- No online or in-turn training, self-authorization or automatic activation.
- No guarantee that a configured external trainer has CUDA, compatible
  checkpoints, Python dependencies, GPU capacity or an evaluation environment.
- No LoRA adapter overlays through the server-context backend. FlyDelta cvec
  sidebands use their separate request-scoped activation path and do not make
  LoRA overlays available there.
- No host policy yet mapping separate planning, research and final-answer
  phases to distinct profiles.
- No semantic replay selection of past conversations.
- No implicit export of evidence to a remote trainer.

## Source anchors

- [`docs/agent/agent-model-adaptation.md`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-model-adaptation.md)
- [`common/agent/adaptation/learning-transaction.h`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/adaptation/learning-transaction.h)
- [`common/agent/adaptation/lifecycle-store.h`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/adaptation/lifecycle-store.h)
- [`tools/agent/host/agent-host-config.cpp`](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/host/agent-host-config.cpp)
