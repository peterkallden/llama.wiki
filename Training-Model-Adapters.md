# Training model adapters

This is the practical companion to [Model adaptation](Model-Adaptation). It
explains how an approved adaptation corpus becomes a usable adapter while
preserving host-owned review and activation.

> **Current reference path:** supervised fine-tuning (SFT) with QLoRA. The
> trainer loads a local Hugging Face causal-language-model checkpoint in 4-bit
> mode on CUDA, trains LoRA weights with PEFT, then converts that adapter to an
> F16 GGUF LoRA overlay for the CLI llama.cpp backend.

This is an offline operation. It is not part of an agent turn, and the worker
does not decide what to train, evaluate its own result, or activate an adapter.

```mermaid
flowchart LR
    A[Approved redacted candidates] --> B[Deterministic JSONL corpus]
    B --> C[Training job and queue]
    C --> D[External QLoRA-SFT worker]
    D --> E[PEFT LoRA adapter]
    E --> F[F16 GGUF LoRA overlay]
    F --> G[Artifact verification]
    G --> H[Baseline/candidate evaluation]
    H --> I[Canary and explicit activation]
    I --> J[CLI model profile]
```

## Technique and rationale

The selected first technique is **QLoRA supervised fine-tuning**:

- **SFT** trains on approved prompt/target pairs. It is suited to bounded
  tool-contract behaviour, repair patterns and explicitly reviewed behaviours.
- **LoRA** changes small low-rank adapter matrices rather than the full base
  model. The base stays unchanged, making rollback and comparison simple.
- **QLoRA** loads the base in 4-bit form while training the LoRA matrices. It
  uses much less GPU memory than full fine-tuning.

The output is an adapter overlay, not a merged base model. The CLI runtime
applies a verified active overlay to the compatible generation context. The
adapter-free profile remains the baseline. Server-context currently rejects
profiles with overlays.

The worker now also supports an explicit DPO projection and the optional
`qlora-dpo` helper. It needs carefully matched chosen/rejected pairs for the
same context; a repaired tool call or user correction alone does not provide
that evidence.

## DPO quick guide and FlyDelta inputs

1. Resolve approved cases with real chosen/rejected responses, contrast and
   verifier provenance. FlyDelta relations may enter through the shared
   training-admission bridge; a direction artifact alone is not training data.
2. Build an immutable DPO corpus with `prompt`, `chosen`, `rejected`, and
   group related examples into one split. Review provenance and redaction.
3. Submit a DPO-objective job with `trainer_kind: qlora-dpo` and configure the
   worker command to invoke `scripts/agent-adaptation-dpo-trainer.py`.
4. Supply the same compatible local Hugging Face checkpoint and CUDA/PEFT/
   bitsandbytes environment as the SFT helper. The helper scores chosen and
   rejected completions against the shared prompt, using the adapter-disabled
   base as reference policy.
5. Verify the resulting artifact and run the ordinary baseline/candidate
   evaluation before staging or activation.

The helper returns `evaluation_status: not_run`; documentation records it as
an integration entry point without production-checkpoint validation. The
package supplies the helper, not its heavyweight training environment.

Source: [SFT/DPO worker and corpus contract](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-model-adaptation.md).

## Run the agent with profiles and adaptation policy

The daemon has three separate policy layers:

| Layer | Host decision | It must not do |
| --- | --- | --- |
| Model residency | Which named generation profiles may be loaded, and the LRU bound for them | Share a session KV cache across profiles or evict a pinned profile |
| Profile selection | Which host-selected profile a turn uses | Let a caller or model supply a model path, adapter path or larger-model escalation |
| Adaptation collection | Which bounded learning signals may become durable transactions | Create an SFT pair, start a worker or change serving weights |

The following illustrates a cautious single-host configuration. The CLI base
is used for the profile that can later carry a LoRA overlay. The research base
may be resident or loaded on demand, but the current configuration does not
automatically route planning, research and final answer to different profiles:
each turn stays pinned to its one host-selected profile.

```json
{
  "schema_version": 1,
  "model": {"profile": "agent-baseline"},
  "models": {
    "directory": "/models",
    "bases": {
      "agent-base": {
        "kind": "generation",
        "backend": "cli",
        "path": "agent-base-serving.gguf",
        "load": "resident"
      },
      "research-base": {
        "kind": "generation",
        "backend": "server-context",
        "path": "research-serving.gguf",
        "load": "lazy"
      },
      "embeddings": {
        "kind": "embedding",
        "backend": "server-context",
        "path": "embeddings.gguf",
        "load": "resident"
      }
    },
    "profiles": {
      "agent-baseline": {
        "base": "agent-base",
        "adapters": [],
        "context_size": 4096,
        "load": "resident"
      },
      "agent-adapted": {
        "base": "agent-base",
        "adapters": ["approved-adapter-id"],
        "context_size": 4096,
        "load": "resident"
      },
      "research": {
        "base": "research-base",
        "adapters": [],
        "context_size": 8192,
        "load": "lazy"
      }
    },
    "routing": {
      "default_profile": "agent-baseline",
      "embedding_model": "embeddings"
    },
    "limits": {
      "max_loaded_generation_models": 2,
      "model_eviction": "lru"
    }
  },
  "runtime": {
    "adaptation": {
      "capture": false,
      "collection_allowed": false,
      "max_evidence": 16,
      "backend": "jsonl",
      "transaction_path": "/var/lib/llama-agent/adaptation/transactions.jsonl",
      "stable_model_facing_tools": ["data.inspect"],
      "domains": {
        "planning": true,
        "tool_use": false,
        "research": true,
        "procedure_learning": true,
        "families": {"data": true}
      }
    }
  }
}
```

The baseline profile is the safe starting default. An adapted profile may name
only an **active, verified registry adapter ID**, never an arbitrary file path.
The adapter must match the base model, tokenizer and chat-template
fingerprints. A canary is evaluation material and is not automatically
servable. Because server-context currently rejects overlays, an adapted profile
uses the CLI backend in this implementation.

The legacy model.path setting remains a single-model fallback only when there
is no models.profiles catalog. Catalog/profile/model-path/loader-setting
changes require a daemon restart; loaded handles and session contexts are not
swapped beneath active turns.

### Adaptation collection settings

Both capture and collection_allowed must be true before evidence is durably
collected. Starting with both false lets an operator deploy the runtime without
quietly accumulating learning data.

- max_evidence bounds the evidence retained for one transaction.
- backend and transaction_path choose the durable ledger. With a persistent
  path, auto prefers Cozo when compiled, then SQLite; jsonl is an explicit,
  portable append-only choice. A requested unavailable backend fails clearly.
- stable_model_facing_tools is a narrow classifier input. It can identify a
  repeated failure of a known stable model-facing contract as possible model
  behaviour; policy, binding, schema, transport and provider failures remain
  operational evidence.
- domains controls collection by learning purpose: planning, tool use,
  research and procedure learning. A tool-family entry is a more specific
  override, applied consistently to native, MCP and OpenAPI tools.

These settings are collection policy only. They do not grant a tool permission,
create a corpus, enqueue a training job, approve a candidate or activate an
adapter. Those remain separate host/operator actions.

## Required inputs

| Need | Required form | Why |
| --- | --- | --- |
| Training base | Local Hugging Face checkpoint directory with model configuration, compatible weights and tokenizer files | Transformers and PEFT train this representation. |
| Conversion base | Local Hugging Face configuration/tokenizer directory for the same base | The GGUF converter needs architecture and tokenizer metadata. It is often the training-base directory. |
| Serving base | Compatible llama.cpp GGUF base model | The CLI profile serves this base with the converted overlay. |
| Training corpus | Approved, redaction-attested deterministic JSONL bundle and manifest | Provides reproducible, auditable SFT pairs. |
| Evaluation suite | Frozen baseline/candidate fixture and revision | Prevents training output from becoming active without comparable evidence. |

The training checkpoint must represent the **same underlying base model,
architecture, tokenizer and chat-template assumptions** as the serving base.
Match fingerprints and revisions, not merely a model-family name. A Q4/Q5/etc.
serving GGUF is not a training checkpoint and the reference trainer rejects it.

The source checkpoint does not have to be stored as F16 specifically. It must
be a normal compatible Hugging Face checkpoint that Transformers can load;
releases may use FP16, BF16 or another supported source format. QLoRA then
loads it in 4-bit for training. The produced LoRA GGUF overlay is currently
converted as F16 because that is the supported llama.cpp adapter artifact in
this path.

## Environment and capacity

The reference trainer requires:

- a CUDA-capable PyTorch runtime and a GPU with sufficient memory for the
  chosen base, sequence length, batch size and LoRA rank;
- an operator-managed Python environment with torch, transformers, peft,
  bitsandbytes and safetensors, plus the converter requirements;
- local access to the Hugging Face checkpoint and conversion base, with no
  trainer download path;
- disk for queue data, temporary adapter/converter files and final overlay;
  and
- a trusted, separately bounded worker process or container.

QLoRA lowers memory pressure but does not make capacity universal. Start with
a small rank, short sequence length, batch size one and gradient accumulation;
tune from observed GPU memory and evaluation results. The reference defaults
are rank 16, alpha 32, dropout 0.05, one epoch, batch size 1, gradient
accumulation 8, learning rate 2e-4 and sequence length 1024.

Worker file/runtime limits do not replace GPU, disk or environment isolation.
Use service/container limits in production, and do not expose secrets through
the inherited trainer environment.

## Package boundary

The agent package ships the worker, adaptation administration tool, reference
QLoRA helper, LoRA-to-GGUF converter and the required Python requirement
manifests. On Debian the executables are installed under /usr/bin; archives
and the Docker image retain the selected installation prefix. Converter modules
live below share/llama-agent/converter and requirement manifests below
share/llama-agent/requirements.

The package deliberately does **not** bundle PyTorch, CUDA, Transformers,
PEFT or bitsandbytes. Those depend on the worker host's GPU driver and Python
environment and are unnecessary for inference and fake-sft queue testing.
Create a separate trusted Python environment, install a PyTorch build matched
to the host CUDA stack, then install the shipped QLoRA and converter requirement
manifests. The base Docker image guarantees Python only; it does not download
training dependencies or start a trainer automatically.

## Prepare the learning material

Do not construct an SFT corpus from raw conversations or arbitrary tool output.
The host first records bounded evidence, classifies the cause, and requires an
approved, redacted learning candidate. The corpus builder emits a deterministic
revision with provenance, held-out exclusions, duplicate handling and a split.

The QLoRA trainer reads only JSONL rows whose split is train. Each needs a
non-empty prompt (or input) and target. Prompt tokens are masked during loss
calculation, so the target is what is taught. Holdout and replay rows belong
to evaluation, not the initial SFT pass.

Review the corpus revision and redaction attestation before training. Revoked
candidates, unbounded external responses, credentials, model scratch text and
full diagnostics are not valid training material.

## Configure and run the worker

The daemon or orchestration job writes an immutable training bundle to the
queue. The worker atomically claims one job; it receives paths in that job
directory, never corpus text on its command line.

First inspect what the worker can actually run:

```sh
llama-agent-adaptation-worker --capabilities
```

Without an external trainer it advertises only fake-sft. That built-in trainer
is for lifecycle tests and produces no loadable adapter.

Register the QLoRA command as an operator-owned argv prefix. Replace the
placeholder paths with compatible local files; do not derive any argument from
a request or model output.

```sh
llama-agent-adaptation-worker --queue /srv/agent/adaptation/jobs \
  --trainer-command qlora-sft python3 \
  --trainer-argument qlora-sft /opt/llama-agent/agent-adaptation-qlora-trainer.py \
  --trainer-argument qlora-sft --model \
  --trainer-argument qlora-sft /models/base-hf-checkpoint \
  --trainer-argument qlora-sft --base-config \
  --trainer-argument qlora-sft /models/base-hf-checkpoint \
  --trainer-argument qlora-sft --converter \
  --trainer-argument qlora-sft /opt/llama-agent/converter/convert_lora_to_gguf.py \
  --watch --poll-seconds 10
```

The worker adds fixed job, corpus, manifest, artifacts and result paths. It
processes one claimed job at a time. One-shot execution suits a scheduler;
watch is a polling service and max-jobs can bound a maintenance run.

Queue states are pending, running, succeeded, failed and cancelled. The worker
maintains a lease while an external trainer runs, observes cancellation, bounds
combined trainer output, validates result schema and verifies artifact location,
size and SHA-256 before publishing success. Retry after a crash/expired lease
is an explicit orchestration decision.

## Evaluate, promote and serve

Successful training only yields an unevaluated result. The host must:

1. Verify the artifact under its configured root and bind it to SHA-256,
   base-model/tokenizer/template fingerprints, corpus and trainer identity.
2. Run the same immutable fixture against the adapter-free baseline and
   candidate profile.
3. Require intended-behaviour, retention and agent-regression gates to pass;
   record comparable turn and intervention counts.
4. Stage the verified result as a canary, then explicitly activate it.
5. Bind the active adapter to a compatible CLI profile and observe it in a
   controlled deployment; retirement restores the adapter-free baseline.

An evaluation status of not_run is valid at the worker boundary but cannot
enter the registry as an active artifact. There is no automatic activation.

## Source anchors

- [Adaptation design, worker contract and QLoRA helper](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-model-adaptation.md)
- [Reference QLoRA trainer](https://github.com/peterkallden/llama/blob/master/scripts/agent-adaptation-qlora-trainer.py)
- [Worker command-line implementation](https://github.com/peterkallden/llama/blob/master/tools/agent/adaptation/agent-learning-worker-main.cpp)
