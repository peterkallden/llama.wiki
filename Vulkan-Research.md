# Vulkan research

This section collects experimental Vulkan work in the llama repository. It is
research documentation, not a supported llama-agent runtime path.

The current research track investigates ASTC-backed weight representations,
GPU-assisted encoding and decode/oracle strategies, cache artifacts and an
opt-in runtime attachment. Its findings and recommended path are kept separate
from supported inference behaviour.

## Current track

- [ASTC-backed Vulkan weights](ASTC-Vulkan)

Future Vulkan experiments should be added here as separate tracks when they
have a distinct representation, runtime boundary or evaluation method.
