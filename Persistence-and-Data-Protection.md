# Persistence and Data Protection

Persistent data is scope-aware and owned by the appropriate store. Memory,
plans, resources and derived artifacts must not be merged into one implicit
global namespace. Research workspaces and resident session state have shorter
cleanup boundaries than durable domain state.

Storage backends such as Cozo and SQLite implement the persistence seam; they
must not change domain semantics, bypass authority checks or silently widen
retention. Hosts should document database locations, backups, deletion and
multi-user isolation for each deployment profile.

## What belongs in each lifetime?

Durable stores contain only the records the host intends to retain: scoped
memory, plans, resource metadata and configured artifacts. A research workspace,
processor scratch directory or resident session lane is temporary unless the
host deliberately materializes an output through the resource boundary.

## What must an operator define?

The deployment must state who can read each store, how namespace/project
isolation is enforced, where backups are held, how deletion propagates to
derived artifacts, and how old schemas are migrated. A database path alone is
not a retention or multi-user security policy.
