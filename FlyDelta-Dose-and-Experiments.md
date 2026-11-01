# FlyDelta dose and experiments

Coefficient size is not the physical size of a representation intervention. Basis
vectors may overlap, differ in norm or act at sites with different residual scales.
FlyDelta therefore separates requested coefficients, composed intervention, calibration
and what the DoseController actually allowed the backend to apply.

## Quantities and calibration

For a composed direction `d=Bc`, calibrated dosing requests a fraction `q` of a reference
residual norm `m`:

$$v_{requested}=q\,m\,\frac{Bc}{\lVert Bc\rVert_2}.$$

`m` uses `median_of_sequence_medians:v1`, giving independent sequences equal weight.
The reference describes an unsteered capture population at a specific site and runtime
layout. It does not predict downstream behavioral change.

| Measurement | Meaning |
| --- | --- |
| Requested/executed strength | Coefficient L2 norm. |
| Requested/proposed/applied intervention norm | Vector norm before coefficient bounds, after bounds, and after safety/backoff. |
| Requested/applied residual fraction | Intervention norm relative to the calibrated residual population. |
| Legacy relative dose | Observed displacement relative to behavior delta, using progress/leakage; different units and reference. |

Version-2 `flydelta_residual_calibration` resources bind model, tokenizer, template,
capture layout, layer/width, runtime configuration, dataset revision, unique sequence IDs
and samples. The current measurement is `final_prompt_row`; the additive intervention
site is identified separately. This does not establish generated-token calibration.
Alternatively a host-approved `flydelta_residual_calibration_inputs` manifest supplies
independent authorized capture references and `unsteered: true`. The host validates,
builds and read-verifies the calibration through the ordinary resource store.

## Search policy and configuration

New daemon coefficient searches default to `direction_dose`; the lower-level coefficient
API retains `raw_coefficients` as its default. Its experimental `residual_fraction` supports
coordinate proposals at a normalized dose; daemon JSON accepts only `direction_dose` or
`raw_coefficients`. `direction_dose` adds signed/mixed directions, a bounded
dose grid and local refinement; cancelling and physically duplicate proposals are excluded.
The current TFO-lite path also supports `direction_dose`, compatible center replay and
bounded mutations; `residual_fraction` remains coordinate-only. An older dose guide's
blanket TFO restriction predates commit `353b0a1c2`.

Merge a choice into the existing FlyDelta configuration:

```json
{
  "runtime": {
    "adaptation": {
      "flydelta": {
        "dose_mode": "direction_dose",
        "dose_calibration_ref": "<authorized calibration resource URI>"
      }
    }
  }
}
```

The URI must resolve to compatible host-approved calibration; it is not a file name
guessed from the model. Missing calibration fails before coefficient inference, while
earlier Bootstrap work has its own requirements. Explicit `raw_coefficients` retains
the former mode. Dose bounds and verifier/lifecycle gates apply in every mode.

## Run and interpret comparisons

Use the [paired dose script](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/scripts/test-agent-flydelta-dose-paired-model-smoke.sh)
for raw versus direction-dose, or the [three-condition script](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/scripts/test-agent-flydelta-dose-comparison-model-smoke.sh)
for raw, normalized and direction-dose. They use a dedicated fixed-rank production-binding
path, serial conditions, fresh manifests and mandatory trace; no daemon worker is started.
Set model/build/device paths using the scripts' options/environment. They have no
wall-clock timeout; interruption stops the active child and prevents later conditions.
The separate [TFO dose smoke](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/scripts/test-agent-flydelta-tfo-dose-smoke.sh)
checks synthetic queue/restart/Deep replay; `--model PATH` adds a separate model scenario.

Comparison identity includes model content, effective context/parallel/cache settings,
budgets, verifier, basis/layer and rendered prompt. Missing or mismatched identities remain
unmatched. Reports preserve original full baseline/candidate text, physical overlay
confirmation and host assessments separately from diagnostic captures. A phase requested
by a plan or proposed next action is not proof it executed.

The fixed proposal ceiling is not equal consumed compute: candidate exhaustion and
deduplication differ across policies. Calibration excludes the evaluated scenario in the
dose smoke, but direction acquisition still uses the replay data; this is not held-out
direction learning. Repeated greedy baselines measure execution variability, not random
decoding quality. The 2026-10-28 record has no completed three-condition dose comparison.
Current dose quality and compute benefits therefore require further matched evidence.

## Source anchors

- [Dose quantities and comparison artifacts](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-flydelta-dose-experiment.md)
- [Current runtime calibration and continuation contract](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-flydelta.md#individual-arm-status-semantic-progress-and-paired-counterfactual-outcome)
- [Current calibrated TFO implementation](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/adaptation/flydelta/experiment/flydelta-coefficient-tfo.cpp)
