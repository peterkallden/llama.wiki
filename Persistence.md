# Persistence

Persistence implements domain contracts; it does not define them.

| Domain | Scope and owner |
| --- | --- |
| Memory | Host/store-owned, scope-aware durable knowledge. |
| Plans | Active and historical structured work, tied to project/session policy. |
| Resources | Authorized descriptors, references, derived outputs and lineage. |
| Research workspace | Turn-local by default; not a second durable memory store. |
| Session/runtime state | Resident host state, cleaned up at lifecycle boundaries. |

Cozo-backed memory, plans, resource metadata and structured data form the
primary richer host profile. SQLite is an optional constrained backend used by
the Android example: it supports memory and plans, but does not currently
replace the persistent resource metadata catalog and has a smaller structured
data capability set. Storage selection must not change the model-facing domain
semantics or bypass scope checks.

## How persistent state is used

```mermaid
flowchart LR
    A[Bound host scope] --> B[Memory and plan stores]
    A --> C[Resource metadata and bytes]
    B --> D[Bounded retrieval or active plan]
    C --> E[Authorized resource reference]
    D --> F[Runtime turn]
    E --> F
    F --> G[Validated durable update or artifact]
```

The runtime reads and writes through domain contracts rather than treating a
database as an unscoped cache. A memory, plan or resource has an identity,
scope and provenance. The store enforces persistence; the runtime decides how a
bounded projection is used during one turn.

Resources have an additional boundary: metadata and bytes are stored
separately. The catalog persists identity, scope, lineage and content hashes;
the blob store persists the bytes. The normal persistent pairing is a Cozo
metadata catalog plus filesystem blobs, rather than one database containing
both. See [Storage Backends and Capabilities](Storage-Backends-and-Capabilities).

## What is durable and what is not?

Memory, plans and authorized resource metadata can survive turns according to
host retention policy. Research workspaces, temporary processor files and
resident session bookkeeping are shorter-lived. Events are operational history,
not a replacement for durable plan or resource state.

## What should operators decide?

Each deployment needs an explicit policy for database locations, backups,
retention, deletion, tenant isolation and upgrade migrations. Changing a
backend must preserve the domain contract or fail clearly; it must not silently
merge scopes or discard user data. See [Schema Evolution and Migrations](Schema-Evolution-and-Migrations).

A backend choice also changes which tools can truthfully be exposed. For
example, SQLite structured data currently supports query and filter operations,
while joins, aggregation, transformations and statistics require the richer
Cozo profile.

## Source home

- [Memory contracts and backends](https://github.com/peterkallden/llama/tree/master/common/memory)
- [Plan contracts and backends](https://github.com/peterkallden/llama/tree/master/common/plan)
- [Dataset and resource persistence adapters](https://github.com/peterkallden/llama/tree/master/tools/agent)
