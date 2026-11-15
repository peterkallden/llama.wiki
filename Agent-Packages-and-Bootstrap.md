# Agent Packages and Bootstrap

An agent package is a portable description of starter knowledge and reusable
planning patterns. It is used to bootstrap a host with procedures and
blueprints; it is not a snapshot of a running agent.

## What is in a package?

The current logical JSON representation contains a package name and version,
procedures, blueprints and executable workflows. Blueprint step IDs and dependencies are local to the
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

The importer supports schema versions 1 and 2. Verification and declared-claim
contracts require schema 2; older importers reject rather than silently drop these gates.
Package signing/trust levels, coordinated uninstall/rollback and broader embedding-model
compatibility remain design areas. Capability declarations and immutable version binding
already exist and should not be described as wholly future work.

## Scoped method libraries

`bootstrap.libraries` imports reusable definitions independently of the caller's task scope:

```json
{
  "bootstrap": {
    "libraries": [
      {"id": "shared", "package": "methods.json", "level": "host"},
      {"id": "team", "package": "team.json", "level": "namespace", "namespace_id": "team-a"},
      {"id": "project", "package": "project.json", "level": "project", "namespace_id": "team-a", "project_id": "study"}
    ]
  }
}
```

Paths resolve relative to the host config; changes require restart. Host libraries are
eligible across authenticated namespaces, namespace/project libraries only within their
bound identities. Candidates use `library-id:blueprint-id`; there is no implicit override
of a host method by a project method. Existing `bootstrap.package` and investigation
package configuration remain reserved host libraries.

Immutable package fingerprints and origin-qualified IDs bind blueprint, workflow,
procedure and handoff resolution. New tasks select current revisions; existing tasks
resume their pinned definitions while the library remains enabled. Removing a library
blocks execution/resume without erasing history. Caller-owned plans/data keep their own
scope; access to a method does not grant access to its author's resources.

Receipts/canonical packages are retained under internal bootstrap resource authority.
If both definition stores are freshly in-memory, startup can reinstall validated historical
packages needed by retained receipts before publishing current candidates. This recovery
does not overwrite persistent definitions or bypass owner/fingerprint checks on reload.

Source: [Template library setup and lifecycle](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-workflows.md#host-configured-template-libraries).

Related pages: [Configuration and Capabilities](Configuration-and-Capabilities),
[Persistence](Persistence), [Compact Contracts and Model Projections](Compact-Contracts-and-Model-Projections), and [Security Model](Security-Model).

## Current starter revisions

The current shared starter package is v49. Its development methods use phased ordinary
planning; older current one-action development definitions have been removed, while
authorized historical library receipts/tasks remain retained. Built-in fallback omits
development methods, so load the JSON library explicitly. Investigation's stable `v1.json`
filename currently contains package v11; its report method can have its own v12 workflow
revision. Package filenames, package versions and individual definition revisions are
separate identities. See [Development methods](Development-Methods).

## Source home

- [Bootstrap package contract](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/agent-bootstrap.h)
- [Portable package JSON format](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/agent-package-json.h)
- [Import and export adapter](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/runtime/agent-runtime-package-io.h)
- [Non-destructive tool catalog bootstrap](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/tooling/catalog/tool-catalog.h)
