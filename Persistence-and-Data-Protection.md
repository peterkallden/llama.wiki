# Persistence and Data Protection

Persistent data is scope-aware and owned by the appropriate store. Memory,
plans, resources and derived artifacts must not be merged into one implicit
global namespace. Research workspaces and resident session state have shorter
cleanup boundaries than durable domain state.

Storage backends such as Cozo and SQLite implement the persistence seam; they
must not change domain semantics, bypass authority checks or silently widen
retention. Hosts should document database locations, backups, deletion and
multi-user isolation for each deployment profile.
