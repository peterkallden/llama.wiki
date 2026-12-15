# Storage backends and capabilities

Storage is selected by the host, but selection is not just a deployment
preference. Each backend has a defined capability set. A host must expose only
the tools and operations that its selected stores can actually perform.

Cozo is the richer current profile: it supports durable memory, plans,
resource metadata and the full structured-data feature set. SQLite is a useful
smaller-footprint profile for memory and plans, and for limited structured-data
queries, but it is not yet a full replacement for the Cozo profile.

## One system, several stores

```mermaid
flowchart TB
    H["Host configuration and retention policy"] --> M["Memory store"]
    H --> P["Plan store"]
    H --> RM["Resource metadata catalog"]
    H --> RB["Resource blob store"]
    H --> D["Structured data store"]

    M --> MC["Cozo or SQLite"]
    P --> PC["Cozo or SQLite"]
    RM --> RMC["Cozo or in-memory"]
    RB --> RBC["Filesystem or in-memory"]
    D --> DC["Cozo or limited SQLite"]
```

The resource boundary is intentionally split. The metadata catalog holds the
resource identity, scope, provenance, lineage, media information and content
hash. The blob store holds the bytes addressed by that hash. This lets an
operator keep large files in a filesystem or future object store without
turning a metadata database into an unbounded blob database.

## Current capability matrix

| Domain | Cozo profile | SQLite profile | In-memory profile | Important limitation |
| --- | --- | --- | --- | --- |
| Memory | Durable records, scoped retrieval and memory relations. | Same public memory-store operations and durable records. | Development/test only. | Search is currently bounded C++ scoring over candidates, not a backend-native vector index. |
| Plans | Durable plan state and event history. | Durable plan state and event history. | Development/test only. | SQLite applies state and event updates in one SQLite transaction; the Cozo implementation currently compensates on failure rather than using one cross-record transaction. |
| Resource metadata | Generic daemon persistent catalog. | Android-specific SQLite catalog implemented; not a generic daemon metadata selector. | Catalog disappears when the process stops. | Desktop `metadata_backend: auto` with a database still selects Cozo. |
| Resource blobs | Not stored in Cozo. | Not stored in SQLite. | Bytes disappear when the process stops. | Filesystem is the current persistent default. S3 is named in configuration but deliberately rejected as not implemented. |
| Structured data/datasets | Query, filter, joins, aggregation, transformations and the current statistics operations. | Query and filter only. | Disabled unless a store is configured. | SQLite does not yet implement joins, aggregation, transformations or statistics. |
| Research drafts/revisions | Scoped revision/CAS indexes with immutable resource payloads. | Research draft/revision indexes now implemented through the shared data-store seam. | Retention depends on selected stores. | Metadata and blobs must also persist; research indexes do not add analytics parity. |

“Same public operation” means an application can use the same domain contract;
it does not imply identical performance, transactions, migration history or
analytical capability.

## Resource storage is two independent choices

The host config contains separate `blob_backend` and `metadata_backend`
settings. With the defaults, blobs use the filesystem and metadata remains in
memory unless a metadata database is configured. Supplying a metadata database
with `auto` selects Cozo; it does not select SQLite.

Android explicitly composes `android_resource_catalog` with filesystem blobs and SQLite
research indexes through the shared host checkpoint/revision seam. This implemented
constrained profile does not introduce a desktop `metadata_backend: sqlite` option.
See [Android integration](Android-Integration).

This is important for operations and deletion. Removing a resource must account
for both its catalog entry and its content-addressed bytes. Backups need both
the metadata database and the blob root. A backup of only one side is not a
recoverable resource store.

## Why Cozo is currently the richer profile

Cozo is not mandatory because local, Android and constrained deployments need
a smaller dependency and simpler storage profile. It is nevertheless the
profile with the broadest current agent functionality:

- it is the generic daemon's current persistent resource metadata catalog;
- it is the default durable structured-data path when a data-store path is
  configured;
- it supports dataset joins, aggregation, transformations and statistics that
  the SQLite data store rejects; and
- it carries the current resource and dataset migration work.

This should not be interpreted as permission for a Cozo-only feature to leak
into an otherwise backend-neutral contract. The host must either remove an
unavailable tool from the effective view or return a clear capability failure.
It must not silently fall back to a weaker operation and present the result as
equivalent.

## Development decisions still open

The current code gives a concrete backlog for backend architecture:

1. Decide how to generalize Android's implemented SQLite resource catalog into a
   portable daemon-selectable backend, with shared migrations/capabilities rather than
   duplicating host-specific storage above the catalog contract.
2. Decide the SQLite structured-data promise: parity with Cozo, an explicitly
   smaller analytics profile, or no durable dataset tools in constrained
   builds. That decision must drive model-visible tool capability resolution.
3. Give resource metadata its own build feature rather than making it depend
   on `LLAMA_MEMORY_COZO`. Memory and resource metadata are separate domains.
4. Define a durable object-store backend for blobs, or remove the unfinished
   S3 option until it has retention, authentication, range-read and cleanup
   semantics.
5. Specify recovery when a metadata write and a blob write cannot be committed
   atomically, and when plan state and history are persisted by different
   backend mechanisms.
6. Publish a compatibility, migration and backup matrix for every supported
   deployment profile.

These are architecture decisions, not merely implementation tasks: they define
which product profiles are trustworthy for long-running user data.

## Source home

- [Android SQLite resource catalog](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/examples/llama.android/lib/src/main/cpp/agent_android_resource_catalog.cpp)
- [SQLite data/research backend](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/data/agent-data-store-sqlite.cpp)
- [Shared research host checkpoint persistence](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/runtime/agent-research-workspace-host.cpp)

- [Resource backend contract](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/resource/resource-contract.h)
- [Resource store composition and backend selection](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/resource/agent-resource-store.cpp)
- [Cozo resource metadata catalog](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/resource/agent-resource-catalog-cozo.cpp)
- [Memory and plan build-time backends](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common)
- [Cozo and SQLite structured-data stores](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/data)
