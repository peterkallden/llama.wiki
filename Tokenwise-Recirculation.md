# Tokenwise recirculation research

This opt-in PoC tests whether a deep representation can improve later token predictions
when replayed into a shallower boundary of the same frozen model. It is a serial CPU
experiment with one sequence and at most one extra pass per token. The production agent
does not automatically invoke it, and it has no FlyDelta learning/promotion connection.

## The algorithm and its retained state

Let `d_t` and `s_t` be destination and source layer-input captures for input token `t`.
The replacement at the shallow boundary is:

$$p_t=\beta d_t+\alpha\frac{\lVert d_t\rVert_2}{\lVert s_t\rVert_2}s_t.$$

Defaults are `alpha=0.1`, `beta=1`; `beta=0.9` is a separate explicit experiment. Input
boundaries are zero-based: boundary zero is the embedding input, and boundary `N>0`
is the output of block `N-1`. Captures are pre-patch; supported hooks are before attention/FFN.

```mermaid
flowchart LR
    H[Committed KV before token t] --> A[Pass A: same token, capture d and s, copy logits]
    A --> R[Synchronize and remove provisional KV at t]
    R --> B[Pass B: replay token t with replacement at shallow boundary]
    B --> K[Commit patched KV at t]
    K --> N[Pass A for token t plus 1]
    A --> O[Readout uses copied A logits]
```

The returned prediction uses **Pass A**, while **Pass B's KV** becomes history for the
next token. B is not an independent fresh generation or a second answer to choose from.
Prefill follows the same serial dependencies. The repository compares this schedule with
recirculation literature, but does not reproduce the paper's full setup or reported results.

Every-token replay patches each position. `targeted_same_token_replay` patches one
identified update position and uses ordinary inference elsewhere. A predetermined
cross-task donor control is norm-matched without consulting the donor's expected answer.
These arms test different hypotheses and should remain separate in reports.

## Backend and failure boundaries

The runner owns ordering/configuration; the backend owns a fresh CPU context, one sequence,
one thread, normal causal attention and no offload/context shifting. Supported graph
architectures are Qwen2, Qwen3 and Phi3. Replay requires exclusive context ownership and
standard KV without SWA, cell sharing, queued copies or pending shifts. Unsupported
memory/architecture/position fails before continuing.

The experimental last-position removal API is not a general transaction or rollback of
sampling/output/earlier shifts. Captures and A logits are copied before B. Row-match alone
does not prove success: B must finish and commit. Invalid captures, failed rewind/decode,
unmatched patch or exceptions discard the context, clear hooks and prohibit reuse.
Disabled execution makes one ordinary pass without capture/patch.

## Build and experiment quick guide

Configure a separate build with `LLAMA_AGENT_BUILD_POCS=ON`,
`LLAMA_RECIRCULATION_POC=ON` and `BUILD_TESTING=ON`; the feature defaults off.

```sh
cmake --build <build> --target llama-recirculation-poc test-agent-recirculation-contract test-agent-recirculation-runner test-agent-recirculation-memory
ctest --test-dir <build> -R '^llama-agent-recirculation-(contract|runner|memory)-ctest$' --output-on-failure
bash pocs/agent/recirculation/smoke.sh <build> <trace-dir> <model.gguf>
```

Commands are run from the source checkout with explicit build/model/output paths. The
wrapper records revision/diff, PoC sources, tests, stdout/stderr and required JSONL trace.
Without a model it runs contracts and records a model skip. Model correctness checks use
32 prompt tokens and continue to 128; `--steps` permits 128-512. Full experiment runs can
take substantial CPU time and use several fresh reference contexts.

The separate `experiment.sh BUILD_DIR MODEL.gguf OUTPUT_DIR` runs development selection,
locks layer/dose choices, then evaluates held-out authored cases and writes `report.json`.
Development and evaluation IDs must not overlap. It compares baseline, every-token,
targeted and donor-control arms, including future-token log-probability gain curves.
The geometry ranking `max(0,cosine)*(1-cosine)` is an unvalidated alignment/novelty heuristic;
no concept-reference direction or safety guarantee follows from it.

## What measurements establish

Correctness compares disabled/identity execution, independent patch-only B replay and
fresh replay of the full patched prefix for A. CPU logit tolerance is
`abs(a-b) <= 1e-4 + 1e-4*max(abs(a),abs(b))`. Metadata-only KV contracts do not establish
tensor correctness; the model smokes add that evidence for their exact models/settings.

For fixed expected/incorrect continuations, answer margin is the difference of summed
token log probabilities. It depends on answer length and the chosen alternative. Paired
lag curves teacher-force the same path. Lag one should have zero treatment effect because
A's logits are read before B can affect history; later lags can reflect changed KV.
These curves are not free-generation accuracy or evidence of resonance.

The source's **2026-11-21** record reports 3/3 contracts and 128-token CPU correctness
smokes for Qwen2.5 1.5B Q4_K_M and Qwen3 0.6B Q8_0. Phi3 hooks were not model-verified.
On six held-out authored cases, Qwen3's development-selected setting raised mean answer
margin from 0.8304 to 0.9211, with four improvements and two regressions. Its geometry-ranked
setting reduced it to 0.6024. Expected-answer preference stayed 3/6; Qwen2.5 stayed 6/6.
These are small mechanism probes, not a general quality or architecture comparison.

The repair mode tests margin-based baseline failures with fresh deterministic retry,
targeted recirculation and prompted reflection controls. `reflection_avoided_proxy` means
only a margin sign change: it is not the agent reflection runtime, a saved real review
round or a code-refactoring benchmark. No persistent serving connection should be promoted
from these fixtures. This wiki review adds no experiment run or current performance result.

## Source anchors

- [Complete PoC contract, commands and dated measurements](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/pocs/agent/recirculation/README.md)
- [Serial runner and failure handling](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/pocs/agent/recirculation/runner.h)
- [Backend ownership](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/pocs/agent/recirculation/llama-backend.h)
- [FlyDelta architectural model](FlyDelta-Architectural-Model), [Model roles](Model-Roles-and-Topology)
