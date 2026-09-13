# ASTC Vulkan runtime integration, residency and fallback

~~~text
validated artifact -> runtime overlay -> policy/device/memory gate
                   -> ASTC provider -> external operation -> Vulkan dispatch
                   -> native GGUF fallback on every rejected condition
~~~

The generic external-operation seam lends ggml-owned device, queue, command
buffer and tensor-buffer views to the opt-in provider. The provider owns ASTC
images, descriptors, pages and cache resources; it must not destroy borrowed
handles, submit a caller-owned command buffer or change normal Vulkan backend
semantics.

Binding uses authoritative GGUF tensor names. Missing artifacts, unsupported
shapes, LoRA/scale-sensitive graph forms, failed device preflight and memory
denials preserve the native operation.

Artifact selection is distinct from residency. Compatible records can be kept
resident when measured image and staging allocations fit the budget; otherwise
they use footprint-aligned bands. D1 maps physical rows directly. D2 maps its
half-height physical image to logical rows and reads the matching layout-map
and scale ranges.

Resident and streamed results must agree with the CPU oracle. This especially
guards padded edges and D2 physical/logical geometry, preventing a range or
layout defect from being reported as compression loss.
