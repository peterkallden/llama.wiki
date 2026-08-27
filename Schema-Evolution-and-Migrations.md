# Schema Evolution and Migrations

Persistent memory, plans, datasets and resource metadata outlive an individual
runtime process. Their storage schema is therefore part of the deployment and
upgrade contract, even though the model-facing domain objects should remain
stable.

## What happens today?

The storage backends create missing relations or tables when they open and
contain targeted migrations for known older layouts. The richer Cozo-backed
profile stores memory, plan and data records; SQLite is also used by the
constrained Android profile. The migration code preserves domain records where
the backend can derive the newer representation, such as adding scoped memory
or dataset row-order information.

Storage selection must not change the meaning of memory, plans, resources or
datasets. A backend may differ in capability and performance, but it must not
bypass scope, authority or lineage rules.

Backend choice does currently affect available functionality. Cozo is the
richer profile for resource metadata and structured data; SQLite does not yet
provide a persistent resource catalog and its data store supports only query
and filter operations. An upgrade or deployment guide must state that profile
explicitly rather than implying that every storage path is interchangeable.

## What should an upgrade guarantee?

An upgrade should:

- identify the stored schema and supported application versions;
- run migrations before the service accepts work;
- make each migration atomic or leave a recoverable state;
- preserve identifiers, scope, provenance and lineage;
- report a clear failure without silently starting with partial data;
- provide an operator path for backup, rollback or restore.

The application should not infer that a missing relation means that all data
can safely be recreated. Missing derived indexes may be rebuildable; durable
memory, plans and user resources require stronger protection.

## What is not yet a single contract?

The repository has backend-specific migration logic, but it does not yet expose
one cross-backend migration registry, rollback policy or release compatibility
matrix. Those are deployment concerns that need to be decided before storage
formats are treated as stable across many releases.

The resource store adds a two-part migration and recovery concern: its metadata
catalog and content-addressed blob root are separate durable stores. There is
not yet a published protocol for atomic cross-store updates, orphan cleanup or
restoring one side when the other side is unavailable. See
[Storage Backends and Capabilities](Storage-Backends-and-Capabilities).

Schema changes should be tested with old fixtures as part of release
verification. A migration is complete only when a service can open the upgraded
store, preserve its scope and lineage, and either continue normally or fail
without data loss.

Related pages: [Persistence](Persistence), [State Ownership and Lifetimes](State-Ownership-and-Lifetimes), [Deployment](Deployment), and [Verification and Limitations](Verification-and-Limitations).

## Source home

- [Memory backends and targeted migrations](https://github.com/peterkallden/llama/tree/master/common/memory)
- [Plan storage backends](https://github.com/peterkallden/llama/tree/master/common/plan)
- [Dataset schema and migration logic](https://github.com/peterkallden/llama/tree/master/tools/agent/data)
