# Agent Packages and Bootstrap

An agent package is a portable description of starter knowledge and reusable
planning patterns. It is used to bootstrap a host with procedures and
blueprints; it is not a snapshot of a running agent.

## What is in a package?

The current logical JSON representation contains a package name and version,
procedures, and blueprints. Blueprint step IDs and dependencies are local to the
package. The installer assigns persisted IDs, scope, session identity,
timestamps and the blueprint kind when the package is installed.

Persisted record IDs, embeddings and live runtime state are intentionally absent
from the portable representation. This allows a package to be imported into a
different store without pretending that it is a complete database backup.

## How is installation handled?

The host validates the package before installation. Existing records are not
silently modified: an updated bootstrap package needs a new stable identity if
it is meant to change established behavior. Procedures may require the same
embedding provider used by normal retrieval. Installed blueprints remain subject
to scope, capability and plan validation when selected later.

The built-in package is only a fallback. A file-based package uses the same
installer path, so there is one installation model rather than separate rules
for built-in and imported content.

## Catalog bootstrap and upgrades

The same non-destructive posture applies when the host bootstraps its built-in
tool catalog and profiles. Missing built-ins may be added, but an existing tool
definition or profile is left unchanged rather than overwritten by an upgrade.
This preserves an operator's local configuration and prevents a package or
binary update from silently broadening authority.

The trade-off is that a changed built-in definition is not automatically
migrated into an existing host. An upgrade that needs to change established
tool/profile behavior requires an explicit migration and operator review. This
is a compatibility policy, not a guarantee that old profiles acquire new
tools.

## What should clients expect?

Importing a package can add durable memory and reusable planning material, but it
does not grant tools, credentials, network access or filesystem authority. A
package cannot override the active host profile. Package content should be
treated as data that needs validation and provenance, even when it came from a
trusted operator.

## Remaining design decisions

The current format has `schema_version` 1, but the project still needs a fuller
compatibility and lifecycle policy: package signing or trust levels, dependency
and capability declarations, upgrade and uninstall behavior, embedding-model
compatibility, and whether an installation can be rolled back as one unit.

Related pages: [Configuration and Capabilities](Configuration-and-Capabilities),
[Persistence](Persistence), [Compact Contracts and Model Projections](Compact-Contracts-and-Model-Projections), and [Security Model](Security-Model).

## Source home

- [Bootstrap package contract](https://github.com/peterkallden/llama/blob/master/common/agent/agent-bootstrap.h)
- [Portable package JSON format](https://github.com/peterkallden/llama/blob/master/common/agent/agent-package-json.h)
- [Import and export adapter](https://github.com/peterkallden/llama/blob/master/tools/agent/runtime/agent-runtime-package-io.h)
- [Non-destructive tool catalog bootstrap](https://github.com/peterkallden/llama/blob/master/common/agent/tooling/catalog/tool-catalog.h)
