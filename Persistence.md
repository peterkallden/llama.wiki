# Persistence

Persistence implements domain contracts; it does not define them.

| Domain | Scope and owner |
| --- | --- |
| Memory | Host/store-owned, scope-aware durable knowledge. |
| Plans | Active and historical structured work, tied to project/session policy. |
| Resources | Authorized descriptors, references, derived outputs and lineage. |
| Research workspace | Turn-local by default; not a second durable memory store. |
| Session/runtime state | Resident host state, cleaned up at lifecycle boundaries. |

Cozo-backed memory and planning are the primary richer host profile. SQLite is
an optional constrained backend used by the Android example. Storage selection
must not change the model-facing domain semantics or bypass scope checks.
