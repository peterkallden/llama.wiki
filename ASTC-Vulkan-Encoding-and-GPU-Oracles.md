# ASTC encoding and GPU oracles

## Why ordinary image encoding was insufficient

astcenc is a standard ASTC encoder, but its public interface is oriented around
image-quality search. Neural weights need another objective: preserve a
matrix-vector product and model behaviour, not image PSNR.

The project therefore extends offline search while retaining legal standard
blocks. A constrained astcenc fork is the intended route for deeper control,
but it preserves standard legal packing and reference decode rather than
writing a clean-room ASTC codec.

## Three distinct oracles

| Oracle | Question it answers | It does not prove |
| --- | --- | --- |
| CPU legality and exact decode | Is the payload standard and what does reference decode reconstruct? | That a target GPU accepts or executes it correctly |
| Vulkan sampled decode | Does the target driver/device decode exported bytes like the CPU reference? | Model quality or encoder optimality |
| GPU scoring checked against CPU | Does accelerated ranking reproduce the CPU objective? | That the GPU created legal ASTC blocks or that a profile is good |

The Vulkan sampler is the ordinary standard ASTC decoder. The GPU encoder is
not a runtime decoder, and GPU ranking is only allowed to speed offline work
after numerical equivalence to the CPU oracle is demonstrated.

## Hybrid GPU encoder

~~~text
GPU proposer -> bounded candidate hints -> CPU astcenc finisher
             -> legal payload and exact CPU decode -> activation ranking
             -> Vulkan sampled-decode gate
~~~

The Vulkan proposer forms physical source blocks and bounded alternatives. The
CPU finisher performs standard encoding, block-info validation and exact
decode, then emits the final 16-byte payload. The scalar candidate remains
mandatory. If GPU setup, shape matching or a shader path fails, the builder
falls back to all-CPU encoding.

This reduces CPU search work and supports prescreens, candidate-delta scoring
and YAQA-style trace scoring without changing deployed bytes. It is an offline
throughput technique, not a claim that GPU proposal alone improves quality.
