# ASTC Vulkan: current recommended research path

This page states the current research default, not a supported production
configuration.

## Chosen baseline

The baseline is standard legal ASTC payloads produced offline, exact CPU
legality/decode validation, exported-byte replay, and native GGUF fallback.
For ordinary matrix work, D1 scalar remains the control. D1 scalar-anchored
gauge variants and D2-LA are evaluated only when they improve their recorded
held-out/model gates.

The runtime is opt-in. A cache is admitted only when model identity,
representation metadata, artifact evidence, device capability and resource
budget all pass. Otherwise the normal GGUF tensor executes.

## Why this path

- It keeps Vulkan decoding standard and hardware-backed.
- It retains a deterministic CPU reference for every deployed byte.
- It separates encoder search, quality selection and runtime resource policy.
- It makes every failed gate safe: native execution remains available.

## What is not a default

Neural candidate search, D2 paired layouts, D2-LA, PV/PV-lite, YAQA objectives,
GPU prescreening, hybrid proposer paths and exact GPU subsets are implemented
evaluation alternatives. They must earn selection through the same evidence
contract and are not silently enabled because they are newer or denser.

See [Offline algorithms and evaluation](ASTC-Vulkan-Offline-Algorithms-and-Evaluation)
and [GPU encoder and compute algorithms](ASTC-Vulkan-GPU-Algorithms).
