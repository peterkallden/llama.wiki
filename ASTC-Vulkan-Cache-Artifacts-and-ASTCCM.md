# ASTC cache artifacts and ASTCCM

## Sidecar cache

Encoding is offline. A cache is a validated model-bound sidecar, not a new GGUF
type. Its manifest identifies source model and tensors, records
representation/profile/evidence, and points to bounded ranges in the ASTC
payload. Optional sidecars carry D2 layout maps, row scales, provenance and a
compiled catalog index.

~~~text
per-tensor artifacts -> validate fingerprints and evidence
                     -> merge deterministic ranges in staging
                     -> manifest + payload + checksums
                     -> atomic cache publication
~~~

The loader verifies model identity, checksums, range boundaries and
representation metadata before binding a tensor. A catalog is only an index; it
cannot override policy, redirect tensors or replace payload validation. Cache
reads can be streamed in footprint-aligned bands, so an aggregate payload is
not automatically a host-RAM requirement.

## Admission and fallback

Runtime policy filters by evidence and compatibility before considering memory
and bitrate. A selected artifact still needs a compatible device and successful
resource reservation. Failure is a normal native GGUF fallback, except where
explicit strict packaging has made an approved resource mandatory.

## ASTCCM compiled models

ASTCCM packages a validated overlay and model material into a transportable,
experimental container.

| Mode | Storage rule | Behaviour on rejected ASTC |
| --- | --- | --- |
| hybrid | Every tensor retains native bytes; ASTC is opportunistic. | Use native tensor. |
| strict | Native bytes are removed only for manifest-owned approved matrix tensors. | Fail model load; never use zero-filled substitutes. |

The bootstrap v2 form contains GGUF metadata and tokenizer information, an
exhaustive native-tensor table, native residual bytes and unchanged validated
ASTC manifest, payload, layout, scale and evidence sections. It uses the
ordinary llama.cpp loader through a small data-source adapter instead of
introducing a GGML type or second loader.

Strict conversion is one-way because it discards selected native duplicates. It
is a deployment assertion only after device and model gates have passed. E1
remains native-backed in both modes until it has its own strict-resource gate.
