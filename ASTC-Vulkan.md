# ASTC-backed Vulkan weights

This is an experimental research track on the kallden/vulkan-astc branch. It
is separate from llama-agent and from the supported llama.cpp Vulkan and GGUF
quantization paths.

The question is whether selected neural-model weights can be stored as
ordinary, legal ASTC texture blocks, sampled by Vulkan fixed-function ASTC
hardware, and reconstructed in a small compute shader:

~~~text
offline encoder -> validated ASTC cache -> runtime overlay
                -> opt-in provider -> Vulkan sampled-image dispatch
~~~

There is no custom ASTC decoder in the shader and no new public GGUF
quantization type. A missing cache, failed validation, unavailable ASTC device,
resource-budget rejection, or unsupported tensor leaves the ordinary native
GGUF path in place.

## Scope and status

The branch contains an isolated PoC, D1/D2 matrix representations, an E1
embedding annex, cache and compiled-model contracts, CPU and Vulkan validation,
and offline GPU-encoder experiments. It remains research-only: experimental
representations are not selected for ordinary inference or released as a
supported model format.

## Start here

- [Current recommended research path](ASTC-Vulkan-Current-Path)
- [Representations and algorithms](ASTC-Vulkan-Representations-and-Algorithms)
- [Offline algorithms and evaluation](ASTC-Vulkan-Offline-Algorithms-and-Evaluation)
- [Encoding and GPU oracles](ASTC-Vulkan-Encoding-and-GPU-Oracles)
- [GPU encoder and compute algorithms](ASTC-Vulkan-GPU-Algorithms)
- [Cache artifacts and ASTCCM](ASTC-Vulkan-Cache-Artifacts-and-ASTCCM)
- [Runtime integration, residency and fallback](ASTC-Vulkan-Runtime-Integration)
- [Quality evidence and diagnostic history](ASTC-Vulkan-Quality-Evidence)
- [Reproducibility and benchmarks](ASTC-Vulkan-Reproducibility-and-Benchmarks)

## Source home

The detailed material lives on
[kallden/vulkan-astc](https://github.com/peterkallden/llama/tree/kallden/vulkan-astc):

- [PoC README](https://github.com/peterkallden/llama/blob/kallden/vulkan-astc/pocs/astc-vulkan/README.md)
- [implementation plan](https://github.com/peterkallden/llama/blob/kallden/vulkan-astc/docs/astc-vulkan-plan.md)
- [research note](https://github.com/peterkallden/llama/blob/kallden/vulkan-astc/docs/astc-vulkan-research.md)
- [work log](https://github.com/peterkallden/llama/blob/kallden/vulkan-astc/docs/astc-vulkan-wip.md)
