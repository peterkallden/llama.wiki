# ASTC Vulkan GPU encoder and compute algorithms

The GPU work is an offline algorithm and evaluation toolkit. It is useful
beyond this project because it separates proposal, legal finishing, exact
decode verification and neural-objective scoring.

## Implemented GPU paths

| Algorithm | Work performed on GPU | CPU or runtime boundary |
| --- | --- | --- |
| D1 and D2 proposer | Build physical source candidates for supported footprints. | CPU finisher turns retained proposals into legal ASTC payloads. |
| Hybrid encoder | GPU proposal followed by CPU astcenc finish. | Falls back to CPU if setup or shape gates fail. |
| Exact subset packing | A small deterministic subset of standard ASTC modes is physically packed on GPU. | Engineering/correctness gate, not normal cache default. |
| D1/D2 prescreen | Broad rate-aware candidate score before exact encode. | Only narrows the CPU exact-search shortlist. |
| Delta score and proposal gain | Parallel activation-space candidate deltas/gains. | Must reproduce CPU objective and selector ordering. |
| YAQA batch/session | Buffer-only trace score over candidate error matrices. | Does not demonstrate ASTC sampled-image capability. |

## GPU algorithm contract

The reusable algorithm shape is:

~~~text
source blocks -> GPU proposal or score -> bounded retained candidates
              -> CPU exact finisher/decode oracle -> selection -> artifact
~~~

GPU acceleration may change search throughput but must not change semantics,
candidate identity, tie-breaking, validation-prefix policy or exported payload
format. The final cache has standard ASTC bytes and representation metadata,
not GPU proposal state.

## Exact subset versus hybrid

Exact subset packing proves endpoint fitting, quantization and physical
128-bit packing for deliberately restricted legal modes. It is valuable as an
independent engineering control but has intentionally limited quality.

Hybrid is the practical current path: GPU supplies a bounded proposal bank;
CPU astcenc remains the legality reference and finisher. This allows more
neural-storage-oriented candidate combinations without asking a shader to
become a general ASTC encoder.

## Validation gates

Every GPU path requires deterministic CPU comparison. Where sampled ASTC is
involved, exported payloads are also checked through Vulkan fixed-function
decode on a capable device. A GPU that runs YAQA or prescreen kernels is not
therefore an ASTC inference target.
