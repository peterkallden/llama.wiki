# Multimodal

Multimodal input follows the same host-owned resource boundary as text. The
host resolves media references and capabilities; the runtime selects a bounded
inference path. Native image/audio support is staged, with OCR and page-image
processors available as capability-gated fallbacks.

The important design rule is that media handling does not create a second
resource or agent model. Derived text, page images and document views retain
source identity and provenance. Capability absence is explicit and does not
silently turn an unsupported input into an ungrounded answer.
