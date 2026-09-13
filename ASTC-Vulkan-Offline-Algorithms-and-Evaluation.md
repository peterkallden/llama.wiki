# ASTC Vulkan offline algorithms and evaluation

The branch contains several implemented alternatives. The common rule is that
each produces or selects only legal candidate payloads and is judged after
exact decoding, not on an assumed encoder result.

## Candidate generation

| Algorithm | Idea | Current role |
| --- | --- | --- |
| Standard astcenc search | Generate legal standard payloads using the reference encoder. | Baseline and mandatory fallback. |
| Neural candidate recall | Retain a wider legal candidate bank and rank after exact decode with neural-weight objectives. | Experimental; promising on some bounded D2 studies, not a universal replacement. |
| Scalar-anchored gauge | Add zero-sum L/A structured alternatives around scalar source. | Main D1 representation alternative, evaluated per tensor. |
| D2 source and layout candidates | Pair rows and test RG/B or R/GB semantics with explicit layout map. | Experimental density path. |
| D2-LA | Use luminance/alpha semantic reconstruction instead of direct pairing. | Experimental representation with positive local evidence; still needs promotion gates. |
| PV and PV-lite | Offline model-preserving rounding/projection around a fixed candidate space. | Diagnostic/experimental; must beat held-out controls. |
| Block-LDLQ and two-sided objectives | Stronger sensitivity-aware objectives. | Implemented configuration/seams; not the default promotion objective. |

## Selection algorithms

Candidate generation and selection are deliberately separate.

1. Generate a bounded legal bank per physical ASTC block.
2. Exact-decode each candidate.
3. Rank with activation error or a stronger trace objective.
4. Commit candidates while maintaining a cached residual.
5. Stop at a validation-selected prefix.
6. Report untouched holdout and, where available, model/logit/loss replay.

Local ranking, cached-residual coordinate descent and Hessian-feedback
selection are comparable only when they receive the same fixed legal candidate
pool. Otherwise a better result could be caused by candidate generation rather
than the selector.

## Objectives

| Objective | Measures | Status and caution |
| --- | --- | --- |
| Weight MSE | Numerical reconstruction error. | Useful diagnostic, insufficient alone. |
| Activation loss | Error in E times X-transpose over captured activations. | Current main selection signal. |
| YAQA | Low-rank two-sided trace score. | Implemented as an additional diagnostic/ranking path; early D2 results do not justify default promotion. |
| Model replay | Relative logits, top-1 agreement and loss delta. | Required for a model-quality assertion. |

## Alternative-algorithm findings

The catalog records negative results too. Generic image-oriented encoding,
simple few-level global fields, some PV sweeps and some D2 forms did not win
their matched held-out/model controls. These are useful results: they bound the
search and prevent old experimental profiles from becoming implied defaults.

See [Quality evidence and diagnostic history](ASTC-Vulkan-Quality-Evidence).
