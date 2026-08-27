# Multimodal

Multimodal input follows the same host-owned resource boundary as text. The
host resolves media references and capabilities; the runtime selects a bounded
inference path. Native image/audio support is staged, with OCR and page-image
processors available as capability-gated fallbacks.

The important design rule is that media handling does not create a second
resource boundary or a separate planner/agent runtime. A multimodal
encoder/projector is a component of the primary inference path, while derived
text, page images and document views retain source identity and provenance.
Capability absence is explicit and does not silently turn an unsupported input
into an ungrounded answer. See [Model Roles and Topology](Model-Roles-and-Topology)
for how this differs from an embedding model or an external delegated agent.

## Source home

- [Host resource and media processing](https://github.com/peterkallden/llama/tree/master/tools/agent/resource)
- [Document and OCR processors](https://github.com/peterkallden/llama/tree/master/tools/agent/resource/processors)
- [Server-context multimodal inference assembly](https://github.com/peterkallden/llama/tree/master/tools/agent/runtime)
