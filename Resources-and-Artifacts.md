# Resources and Artifacts

Resources are the cross-platform input and derived-output boundary.

```text
Android content://
Web upload
CLI file
MCP attachment
       |
       v
common resource reference
       |
       +--> bounded read / chunking
       +--> processor representation
       +--> dataset or document view
       +--> generated artifact
```

Keep these concepts distinct:

- **Resource** — source material authorized for a scope.
- **Representation** — a derived interpretation such as normalized text or document JSON.
- **Dataset** — an analytical representation with dataset provenance.
- **Artifact** — generated user-facing output.

References carry identity, scope, lineage and bounded ranges instead of leaking
raw filesystem paths into common runtime semantics. Processors are host-selected
and retain source/output provenance. Research workspaces are turn-scoped and
ephemeral by default.
