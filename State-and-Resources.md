# State and resources

The runtime separates transient turn state from persistent stores and from
host-owned resource authority.

- Memory and plans are scope-aware and can use Cozo.
- SQLite is an optional constrained storage profile, used by the Android example.
- Resources have descriptors, references, lineage and bounded range reads.
- Processors can derive text, document JSON, datasets or page images while
  retaining provenance and enforcing size/policy limits.
- Research can retain chat drafts and published project/session revisions through scoped resources and Cozo heads.
- Project graph proposals and investigation case revisions have separate evidence/authority semantics.
- Continuation checkpoints carry bounded progress and resource/plan provenance.

The resource boundary is implemented across `common/agent/`,
`tools/agent/resource/` and the resource examples in `docs/examples/`.

## Source home

- [Scope and resource runtime contracts](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent)
- [Resource storage and processing](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/resource)
- [Copyable host and resource examples](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/docs/examples)
