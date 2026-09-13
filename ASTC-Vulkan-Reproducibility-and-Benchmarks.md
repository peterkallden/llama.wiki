# ASTC Vulkan reproducibility and benchmarks

Every benchmark must name its question. Codec legality, GPU decode correctness,
model quality and runtime performance are separate experiments.

## Reproducibility record

Record source model fingerprint and precision, runtime base, tensor names and
shapes, representation/footprint, encoder version, source traces and
calibration-validation-holdout split, artifact checksums, device/driver, and
the exact native baseline.

Artifact replay must use exported bytes. Re-encoding while evaluating can hide
cache, metadata or source-selection mistakes.

## Benchmark matrix

| Question | Required comparison |
| --- | --- |
| Legal encoding | CPU astcenc block information and exact decode |
| Device correctness | CPU decoded values versus Vulkan sampled decode |
| Representation quality | Same source, split and rate with D1/D2/native controls |
| Model quality | Prompt/corpus replay with logits, top-1 and loss reporting |
| Runtime benefit | Matched real native kernel, shape, device and memory state |

Nominal bitrate is reported alongside actual payload, metadata and Vulkan
allocation bytes. It is not an inference-speed claim.

## Suggested recipes

Maintain recipes for a D1 sidecar, D2 plus E1 compiled model, exported-byte
replay, strict conversion after evidence passes, and a matched native-versus
ASTC device benchmark. Each recipe should say which claim it validates and
which claims remain open.
