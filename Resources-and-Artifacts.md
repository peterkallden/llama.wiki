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
and retain source/output provenance. Research can persist chat-owned drafts and
project/session revisions; authorized source retention preserves their readable lineage.
Document heads, report snapshots and saved visualization projections use the same resource
boundary. See [Documents, reports and visualizations](Documents-Reports-and-Visualizations).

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

## Datasets are scoped analytical views

A dataset is not a filename or a model-chosen table name. It is a host-owned
structured view identified by a canonical `dataset://` URI and authorized in a
namespace/project/session/turn scope. The runtime presents a bounded inventory
of usable descriptors; a model can select from that inventory or bind the
result of an earlier completed step, but cannot invent a dataset URI.

```mermaid
flowchart LR
    A["Authorized source resource"] --> B["Host processor, importer\nor API materializer"]
    B --> C["Dataset descriptor\nURI, schema, scope"]
    C --> D["Bounded runtime\ndataset inventory"]
    D --> E["Validated data tool"]
    E --> F["Derived dataset or\nbounded observation"]
    B --> G["Provenance: source URI,\ncontent hash and lineage"]
    F --> G
```

An OpenAPI collection can become a temporary dataset only when it is bounded,
shallow and tabular enough for a trustworthy projection. Its raw response is
first recorded as a turn-scoped resource, and the derived dataset points back
to that resource through `source_resource_uri`. Nested, heterogeneous or
oversized results stay resources rather than being misrepresented as tables.
Native and MCP results may also carry `dataset_refs`, but their shape and
authority are validated before the host admits them as local data inputs.

Dataset references travel in tool results, observations, working state and
continuation checkpoints so later steps retain provenance. Derived datasets
default to turn scope; retention requires an explicit host-controlled
promotion rather than an accidental durable table. See [OpenAPI
Providers](OpenAPI-Providers) and [Sessions and Turns](Sessions-and-Turns).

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
the blob store stores opaque bytes. In the generic daemon the catalog is either in-memory or
Cozo-backed. Persistent blobs are normally stored on the filesystem. SQLite is
not currently a generic daemon metadata selector. Android explicitly composes a dedicated
SQLite descriptor catalog with filesystem blobs so scoped handles can survive restart.
S3 remains a declared future blob option, not an implemented backend.

This split makes it possible to choose a durable blob location without giving
the model direct path access. It also means operators must back up and delete
both sides together: metadata without blobs cannot be read, and blobs without
metadata have no authorized resource identity.

For the full capability matrix and the remaining backend decisions, see
[Storage Backends and Capabilities](Storage-Backends-and-Capabilities).

## Source home

- [Portable resource contracts](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/resource)
- [Resource store, catalog and processing service](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/resource)
- [Dataset representation and storage](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/data)
