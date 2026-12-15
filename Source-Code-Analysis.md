# Source code analysis

The `code` family helps an agent navigate an authorized repository before changing it.
It separates provider-reported source structure from execution evidence: a call graph
can suggest what to inspect, while a source snapshot and development receipt identify
what was actually built or tested.

| Operation | Result |
| --- | --- |
| `code.inspect` | Repository/provider readiness, compilation database information and available operations. |
| `code.refresh` | Reconcile watched files/compilation database and restart the semantic session on the next query; no compilation is launched. |
| `code.symbols`, `code.references` | Semantic locations, or explicitly labelled bounded text matches without a semantic provider. |
| `code.calls` | One-hop callers/callees with call-site provenance. |
| `code.impact` | Repeated bounded call-hierarchy traversal, with partial results and continuations. |
| `repository.snapshot`, `repository.diff` | Exact source manifest, or bounded tracked/untracked change inspection. |
| `development.build`, `development.test` | Host-selected execution against an optional immutable source snapshot, retaining receipts. |

## Provider and coverage

The host configures the repository root and clangd through
`diagnostics.semantic_backend: "clangd"`. CLI, daemon and MCP use the shared resolver.
The implementation lives under `tools/agent/code/`; compiler, formatting and crash
diagnostics remain separate. A readable compilation database improves project indexing.
`code.inspect` reports its status, not a claim that all translation units are indexed.

Clangd indexes asynchronously and reuses its disk cache. Semantic responses therefore
report incomplete project coverage even when every returned entry was parsed. An empty
result does not prove absence. A regular-file `path_hint` opens that file before a
symbol query; other searches can precede index readiness. Semantic columns are one-based
UTF-16; text fallback uses UTF-8 byte columns. External/malformed locations are excluded
and reported as coverage limits.

`code.impact` permits depth 1-3, 2-64 nodes and 1-128 edges. It preserves canonical
provider locations and repeated call-site provenance, and can return a collected graph
plus safe provider-failure details when a later expansion fails. Continuations expose
arguments for another bounded call. These bounds and static calls do not establish
complete impact, runtime reachability, data flow or external effects.

## Source revision and optional reading context

Canonical inspect/symbol/reference/call/impact responses now include `source` before the
query and `source_after` afterwards. Available Git observations record canonical local
repository ID, checkout root, full HEAD revision, branch, requested location, dirty state
and observation time. `source_files` adds bounded returned-path observations. Git inspection
failure is unknown metadata, not necessarily failure of the authorized analysis.

`revision_unchanged_during_query` compares HEAD values, not an atomic byte snapshot.
Dirty sources are identified rather than content-hashed. Use this evidence to populate
[graph source references](Project-Context-Graph), and snapshots/hashes when exact bytes
matter. Inspection reports `start_on: semantic_query`: a not-running clangd session before
the first semantic query is expected, and inspection alone does not start it.

`repository.search` and `workspace.search` accept `context_lines: 0..5` (default zero).
Numbered context and previews are bounded to 256 UTF-8 bytes per line with truncation
markers, sharing the existing output budget. `code.symbols` retains provider-reported
container/declaration detail when available; text matches do not gain inferred semantics.

Opt-in `code.references.include_context: true` adds at most two lines before/after each
reference and provider-reported enclosing function/method/constructor metadata. Missing
or flat symbol information is labelled, never guessed from braces. Enrichment is bounded
to 16 files, 512 KiB reads per file and a 4 MiB excerpt cache. Optional context is omitted
before reference locations under output pressure, with an explicit status. Hierarchical
DocumentSymbol support is negotiated; flat range starts are labelled as such. None of
these additions establishes project-wide index completeness.

## Watching files and compilation inputs

The daemon now retains one host-owned clangd provider across turns. A reusable project
file-watch service uses recursive Linux inotify with periodic reconciliation, or bounded
polling elsewhere. It tracks source/header/build inputs without following symlinks and
skips `.git`, build/cache and agent data directories. Rename/create/delete/branch-change
and queue-loss paths produce events or reconciliation. Open documents receive versioned
`didChange`/close updates; other changes use watched-file notifications.

`code.inspect` separates latest observed and consumer-acknowledged change generations,
watcher backend, reconciliation state and compilation-input staleness. Forwarded/acknowledged
events do not prove that clangd finished indexing; project coverage remains unknown.

Optional `diagnostics.compile_commands_source` and `compile_commands_destination` let the
host validate and atomically publish a bounded compilation database from a changing build
tree to a stable clangd location. The explicit source can be watched even inside an excluded
build tree. Invalid input preserves the last valid copy and reports sync error/staleness.
`code.refresh` schedules reconciliation/publication and stops the session for the next query;
it never runs CMake or a compiler. This watcher belongs to the agent host, not the MCP client.

## From analysis to reproducible development evidence

```mermaid
flowchart LR
    A[Inspect symbols and bounded call graph] --> B[Capture baseline source snapshot]
    B --> C[Patch with baseline checks]
    C --> D[Capture post-change snapshot]
    D --> E[Materialize exact bytes in workspace]
    E --> F[Build or test host target]
    F --> G[Retained receipt and stdout/stderr]
```

A complete `code-source-snapshot.v1` binds file bytes, modes and a manifest hash.
`workspace.patch` checks the selected baseline and records before/after hashes in a
`workspace-change-receipt.v1`. Build/test must use a **post-change** snapshot to say
anything about the patch. The host materializes it at `/workspace/source`; incomplete
snapshots cannot authorize mutation or materialization.

With resource storage, `development-execution-receipt.v1` binds target, configuration,
filter, terminal status, runner, usage and selected source hash. Failed runs retain
artifacts too. Storage failures remain explicit. This identifies staged source bytes;
external dependencies, images and compiler state are not automatically pinned.

## Quick guide

Configure the repository root, clangd backend and compilation database; call
`code.inspect` before relying on semantic operations. The starter methods
`workflow://code/overview` and `workflow://code/entry-point-investigation` provide bounded
orientation and entry-point exploration. Optional impact analysis is offered only when
the provider reports support. A live call graph is a transient chat projection, not a
saved revision-stable analysis artifact; use snapshots for development evidence and
explicit [project graph](Project-Context-Graph) proposals for durable orientation.

`diagnostics.semantic_request_timeout_ms` defaults to 180000 ms and bounds each clangd
request. Multi-request operations also check the tool budget between responses. Shared
end-to-end deadline/cancellation propagation into an in-flight clangd call remains work
to do; increasing a request timeout does not establish a hard whole-operation deadline.

## Source anchors

- [Provider setup, source contracts and limitations](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/code-analysis.md)
- [Clangd provider, LSP session and projection](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/code)
- [Snapshot validation boundary](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/sandbox/source-snapshot.h)
