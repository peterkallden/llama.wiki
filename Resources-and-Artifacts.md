# Resources and Artifacts

Resources are the cross-platform input and derived-output boundary.

```mermaid
flowchart TD
    A[Android content URI] --> E[Common resource reference]
    B[Web upload] --> E
    C[CLI file] --> E
    D[MCP attachment] --> E
    E --> F[Bounded read and chunking]
    E --> G[Processor representation]
    E --> H[Dataset or document view]
    E --> I[Generated artifact]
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

## How a file or upload moves through the system

The host first creates an authorized resource reference. The runtime can pass
that reference to a bounded reader or processor, which may create a derived
representation such as text, document structure, page images or a dataset.
Generated output is published as an artifact only through the configured
resource/artifact path. This means a client can trace a result back to its
source without giving the model arbitrary host filesystem access.

An artifact is not automatically durable or public. Retention, download access
and cleanup follow the host's resource policy and the selected execution
backend.

## How resource storage is divided

Each resource has two persistent concerns that are deliberately kept separate:

```mermaid
flowchart LR
    A["Resource descriptor"] --> B["Metadata catalog"]
    A --> C["SHA-256 content reference"]
    C --> D["Blob store"]
    B --> E["Scope, provenance, lineage and access checks"]
    D --> F["Bounded byte and range reads"]
```

The metadata catalog stores the descriptor and its authority-relevant context;
the blob store stores opaque bytes. Today the catalog is either in-memory or
Cozo-backed. Persistent blobs are normally stored on the filesystem. SQLite is
not currently a resource metadata backend, and S3 blob storage is declared as
a future option rather than an implemented one.

This split makes it possible to choose a durable blob location without giving
the model direct path access. It also means operators must back up and delete
both sides together: metadata without blobs cannot be read, and blobs without
metadata have no authorized resource identity.

For the full capability matrix and the remaining backend decisions, see
[Storage Backends and Capabilities](Storage-Backends-and-Capabilities).

## Source home

- [Portable resource contracts](https://github.com/peterkallden/llama/tree/master/common/resource)
- [Resource store, catalog and processing service](https://github.com/peterkallden/llama/tree/master/tools/agent/resource)
- [Dataset representation and storage](https://github.com/peterkallden/llama/tree/master/tools/agent/data)
