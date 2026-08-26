# State and resources

The runtime separates transient turn state from persistent stores and from
host-owned resource authority.

- Memory and plans are scope-aware and can use Cozo.
- SQLite is an optional constrained storage profile, used by the Android example.
- Resources have descriptors, references, lineage and bounded range reads.
- Processors can derive text, document JSON, datasets or page images while
  retaining provenance and enforcing size/policy limits.
- Research workspaces are turn-scoped and ephemeral by default.
- Continuation checkpoints carry bounded progress and resource/plan provenance.

The resource boundary is implemented across `common/agent/`,
`tools/agent/resource/` and the resource examples in `docs/examples/`.
