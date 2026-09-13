# ASTC Vulkan quality evidence and diagnostic history

## A claim ladder

1. Codec legality: astcenc accepts the block and reference-decodes it.
2. Runtime correctness: Vulkan sampled decode and shader reconstruction agree
   with the CPU oracle for exported bytes.
3. Representation quality: activation, logit and loss replay meet a recorded
   held-out evidence gate.
4. Operational performance: a matched target-device benchmark shows a benefit
   against the actual native kernel.

Passing one level does not imply the next. A valid D2 8x5 payload can be
experimental because rollout or model evidence is incomplete; experimental
does not mean malformed ASTC.

## Avoiding false quality diagnoses

Several apparent quality regressions were integration defects, not ASTC coding:

| Symptom | Actual issue | Required response |
| --- | --- | --- |
| D2 failures | Cache seams, resource wiring or replay setup | Do not call them codec-quality failures once exported-byte CPU/Vulkan replay passes. |
| Earlier scalar-latent pilots | Affine metadata/export bug shifted decoder offset | Discard those pilot values after the correction. |
| Boundary concerns | Padding, physical/logical geometry and layout-map addressing | Test deterministic edge padding and resident/streamed equality against the CPU oracle. |
| GPU disagreement | Resource, lifecycle or dispatch integration | Establish CPU/Vulkan exported-byte agreement before reading model metrics. |

This history must stay visible: a reader can otherwise infer bad encoding from
a failure that was actually a metadata, geometry or lifecycle defect.

## Bitrate is not quality

Bits per weight describe ASTC payload density. They omit padding, layout maps,
affine/scaling metadata, cache headers and runtime image allocation. Lower rate
is considered only after compatibility and quality pass. A compact policy may
choose the lowest passing rate; relaxed evidence remains labelled research-only.

Each evidence record should include source/base, byte sizes and checksums,
splits, activation/model metrics, CPU and Vulkan agreement, target
device/driver and native baseline.
