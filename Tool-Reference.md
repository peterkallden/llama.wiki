# Tool reference

This reference inventories **104 built-in tool definitions in 23 name families**, checked
against `kallden/agent-model-adaptation` at `8ff74d80ad` (2026-12-15). It describes the
catalog, not a promise that all tools are executable in a particular installation.
Configured MCP tools and OpenAPI operations extend this inventory dynamically.

## How to read the reference

Tables summarize purpose, principal inputs and domain results. Inputs shown together
are not necessarily all required: schemas contain alternatives, host bindings and optional
limits. The current projected schema is the exact model contract, and canonical execution
validation still applies. Results may arrive in the native/MCP `ok`/`result` envelope with
additional resource/dataset references; table descriptions are not complete output schemas.

A usable tool needs an enabled definition, an authorized profile/caller view, an executor
binding and its required backend. Writes can additionally require policy or confirmation.
`all-configured` includes enabled native definitions dynamically but bypasses none of these
checks. App-only definitions belong to the catalog while remaining outside ordinary model
selection. Daemon commands such as `flydelta.admit_concept` are not tools in this inventory.

For what this host actually exposes, inspect daemon readiness/tool status, the web client's
tool list, or MCP `tools/list` under the intended caller identity. App-discovery status and
model-visible listings can differ. See [Tools and capabilities](Tools-and-Capabilities)
for providers/policy and [Catalog and navigation](Tool-Catalog-and-Navigation) for routing.

## Repository work and coding

### repository: inspect source and Git state

Paths are relative to the host-authorized repository. Reads/searches are bounded;
incomplete coverage is explicit. Snapshots require resource storage for retained bytes.

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `repository.list` | Browse a directory tree. | Optional `path`, `depth`. | Bounded entries. |
| `repository.search` | Find text in the worktree. | `query`; optional path/result limit and `context_lines` 0-5. | Matches, optional numbered context and coverage/stop reason. |
| `repository.read` | Inspect source lines. | `path`; optional line interval. | Whole-line page, exact-byte SHA-256 and next-line/coverage metadata. |
| `repository.snapshot` | Retain a source baseline. | No model arguments. | Immutable manifest/file resources, revision and completeness. |
| `repository.diff` | Inspect changes against HEAD. | Optional path, `include_untracked`, byte limit. | Bounded diff/previews and omissions. |
| `repository.log` | Inspect commit history. | Optional `limit`. | Bounded Git log. |
| `repository.status` | Inspect worktree state. | No model arguments. | Bounded status. |
| `repository.changed_files` | Locate changed files. | No model arguments. | Bounded change list. |

### code: semantic source navigation

The canonical code-analysis family uses a configured semantic provider, currently clangd.
Symbols/references can fall back to labelled text matches. Calls/impact require semantic
support. Semantic locations use one-based lines and UTF-16 columns. Index coverage is
unknown even after watched-file delivery. See [Source code analysis](Source-Code-Analysis).

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `code.inspect` | Check analysis readiness. | Optional repository-relative `path`. | Provider, compilation database, watcher and capability status. |
| `code.refresh` | Reconcile inputs and refresh the semantic session. | No model arguments. | Refresh/sync status; does not compile or prove indexing finished. |
| `code.symbols` | Find definitions. | `symbol`; optional `path_hint`, result limit. | Semantic locations or labelled text matches. |
| `code.references` | Find uses of a symbol. | `symbol`, source location; optional `include_context`. | References, source observations and optional excerpts/enclosing-function metadata. |
| `code.calls` | Inspect immediate callers/callees. | `symbol`, source location, optional direction/limit. | One-hop relationships and graph projection. |
| `code.impact` | Explore a call neighborhood. | `symbol`, source location, direction/depth/node/edge limits. | Bounded multi-hop graph, limitations and continuations. |

### diagnostics: interpret diagnostics and failures

Most operations normalize supplied output; they do not execute a compiler/formatter/test.
Semantic navigation callbacks coexist with the canonical `code` family. Native-crash
analysis requires an authorized executable/dump and configured host debugger support.

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `diagnostics.compile` | Parse compiler messages. | `output`. | Normalized diagnostics. |
| `diagnostics.symbol` | Find definitions through the diagnostics seam. | `symbol`, optional path hint/limit. | Semantic definitions or text fallback. |
| `diagnostics.references` | Resolve references through the diagnostics seam. | `symbol`, definition path/line/optional column. | Bounded references or fallback matches. |
| `diagnostics.call_hierarchy` | Inspect immediate callers/callees. | `symbol`, source location, optional direction/limit. | One-hop semantic relationships. |
| `diagnostics.test_failures` | Summarize test failures. | `result`. | Grouped failure diagnostics. |
| `diagnostics.format` | Interpret formatting-check output. | `output`. | Reported formatting violations; no formatter run. |
| `diagnostics.include_graph` | Parse include relationships. | `output` from include trace/explicit edges. | Include graph; a flat dependency list is not equivalent. |
| `diagnostics.native_crash` | Inspect a post-mortem crash. | `executable`, `dump`. | Bounded debugger analysis. |

### workspace: inspect and modify the authorized workspace

Workspace authority is host-owned. Patch operations require write permission and hash/
snapshot checks; they are not arbitrary filesystem access.

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `workspace.list` | Browse workspace entries. | Optional `path`, `depth`. | Bounded tree. |
| `workspace.read` | Read workspace text. | `path`, optional line interval. | Whole-line page and continuation/coverage. |
| `workspace.search` | Search workspace text. | `query`, optional path/result limit and `context_lines` 0-5. | Matches/context with partial-coverage status. |
| `workspace.patch` | Apply bounded line edits. | `path`, `operations`; hash/snapshot binding when supplied. | Change result and retained before/after receipt when configured. |

### development: execute declared build/test targets

Targets, configuration, runner and sandbox policy are host-approved. These tools are
distinct from parsing logs. A complete `source_snapshot_ref` stages the selected bytes;
use a post-change snapshot to evaluate a patch. See [Development methods](Development-Methods).

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `development.build` | Build a named target. | `target`; optional configuration, source snapshot and resources. | Execution status, output/artifacts and retained receipt when configured. |
| `development.test` | Run a named test selection. | `target`; optional configuration, filter, timeout, snapshot/resources. | Execution status, output/artifacts and retained receipt when configured. |

## Project context, memory and planning

### graph: project relationships and descriptions

Requires a configured project and the current Cozo graph backend. Proposals remain
unverified; write/proposal policy is separate from read availability. Revision/version
checks protect updates. See [Project context graph](Project-Context-Graph).

Proposal endpoints, assertions and descriptions can include bounded structured `sources`.
Authorized graph reads can report per-source revision currentness, separately from claim
truth. Code responses supply before/after source observations; neither freezes source bytes.

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `graph.find` | Resolve a name/path to graph nodes. | `query`, optional limit. | Matching IDs and truncation. |
| `graph.get` | Read a node/relation and history. | `id`; optional observation/assertion/description offsets. | Record with bounded history pages. |
| `graph.expand` | Browse a neighborhood. | `id`, optional depth. | Bounded nodes/relations and visualization. |
| `graph.search` | Filter saved relationships. | At least one endpoint/relation/kind/status filter; optional limit. | Matching edges/endpoints with proposal status. |
| `graph.source` | Inspect a source graph explicitly. | `source`, its normal `arguments`. | Authorized code/research/investigation result; not automatically persisted as a proposal. |
| `graph.link.propose` | Propose a relationship. | `from`, `to`, `relation`, `rationale`; optional evidence/revision refs. | Scoped relation/assertion publication. |
| `graph.describe.propose` | Add a sourced note to a node/entity. | Existing `id` or `node`, `description`, `expected_revision`. | Revisioned description, optionally a new isolated node. |
| `graph.retract.propose` | Propose withdrawing a relation. | `id`, `expected_version`, `rationale`. | Retained history with pending retraction. |

### memory: scoped retrieval and proposals

Uses the configured memory store/retrieval provider. Mutation tools are policy-gated
proposals, not unrestricted writes or hard deletion. Scope and validity semantics apply.

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `memory.search` | Retrieve relevant memories. | `query`; optional limit, `as_of`, `history`. | Scoped hits under current/history semantics. |
| `memory.get` | Read a retrieved record. | Opaque `id`. | Authorized memory record. |
| `memory.inspect` | Inspect store state. | No model arguments. | Bounded scoped statistics. |
| `memory.conflict_check` | Find potential conflicts. | `content`. | Candidate conflicting records. |
| `memory.remember` | Propose persistent knowledge. | `kind`, `content`; optional importance/confidence/rationale. | Policy-evaluated memory proposal/result. |
| `memory.propose_update` | Propose a correction/merge. | `id`, `expected_version`, `content`, `rationale`. | Version-checked proposal/result. |
| `memory.propose_forget` | Propose archival. | `id`, `rationale`. | Archival proposal, not hard deletion. |
| `memory.link` | Propose a typed link. | `from`, `relation`, `to`, `rationale`. | Memory/memory or memory/plan relationship proposal. |
| `memory.compact_propose` | Propose consolidation. | `source_ids`, `content`, `rationale`. | Scoped consolidation proposal. |

### plan: current plan and proposed operations

The host binds the active plan; model operations remain subject to policy and reserved
host-only observation rules. A proposal cannot manufacture execution evidence.

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `plan.get` | Inspect the bound plan. | Optional completed/history flags. | Bounded plan projection. |
| `plan.propose` | Propose plan changes. | `expected_version`, `operations`. | Host-policy evaluation of version-checked operations. |

### research: publication of retained research

| Tool | Purpose | Principal inputs | Result and requirements |
| --- | --- | --- | --- |
| `research.workspace.publish` | Publish the current draft. | No model arguments; draft is host-bound. | Immutable research revision with CAS; explicit confirmation and configured persistence required. |

## Data, documents and retained outputs

### dataset: select and inspect structured inputs

For tools offering `dataset`, `resource` or `path`, select exactly one source. References
must be authorized; paths are repository-relative. Supported importers/backends determine
which resources can become datasets. A displayed sample is not complete coverage.

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `dataset.list` | Discover registered datasets. | Optional path/result limit. | Deterministically ordered inventory. |
| `dataset.select` | Resolve a host-visible dataset name. | `name`. | Selected registered dataset identity. |
| `dataset.inspect` | Inspect an analytical input. | One of `dataset`, `resource`, `path`. | Descriptor/schema/provenance metadata. |
| `dataset.schema` | Read typed columns. | One source; optional row bound. | Bounded schema. |
| `dataset.sample` | Inspect rows. | One source; optional `rows`. | Bounded sample and coverage. |
| `dataset.validate` | Check data rules. | One supported CSV source and `rules`. | Null/uniqueness/range/allowed-value findings. |

### data: structured operations

Requires a capable data backend and scoped dataset inputs. Not every backend implements
every operation. These are declarative contracts, not arbitrary SQL or executable code.

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `data.query` | Query rows/columns. | `dataset`; optional select/predicates/order/limits/materialization. | Positional rows plus column names, coverage and optional derived dataset. |
| `data.filter` | Filter rows. | `dataset`, `conditions`; optional scan/result limits. | Bounded filtered result or materialization. |
| `data.aggregate` | Compute grouped measures. | `dataset`, `measures`; optional `group_by`/limits. | Aggregate rows and coverage. |
| `data.join` | Combine datasets by keys. | `left`, `right`, `on`; optional join type/limits. | Joined result or derived dataset with lineage. |
| `data.transform` | Apply declared column operations. | `dataset`, `operations`; optional materialization. | Transformed result/dataset. |

### statistics: summaries and distributions

Uses backend capabilities and declared column types; unknown types are not silently
numeric. Null, empty and truncated results have different meanings.

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `statistics.describe` | Summarize numeric columns. | `dataset`; optional columns/grouping/scan bound. | Selected columns, measures/groups and scan coverage. |
| `statistics.outliers` | Detect numeric outliers. | `dataset`; column selection, grouping and IQR settings. | Bounded outlier findings. |
| `statistics.value_counts` | Count distinct values. | `dataset`, `column`; optional limits. | Frequencies including nulls. |

### document: tables and editable revisions

Table tools use host-selected representations/importers. Editor tools use authorized
resources, immutable document revisions and configured processors for import. Saves and
patch application need current revision and write authority. First-party app grants are
specific to the opened document; model patch proposals do not apply themselves. See
[Documents, reports and visualizations](Documents-Reports-and-Visualizations).

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `document.tables` | Discover document tables. | `resource`; optional result limit. | Table catalog with names/indexes/node IDs. |
| `document.table` | Resolve a table. | `resource` and table name/index/node ID. | Bounded dataset handle. |
| `document.create` | Start a user document. | `operation_id`, optional title. | First immutable document revision. |
| `document.open` | Read a saved revision. | `document_uri`. | Structured document, editable/rendered Markdown and provenance. |
| `document.import` | Import selected TXT/Markdown/DOCX. | `source_uri`, `operation_id`. | Document revision, source lineage and import limitations. |
| `document.save` | Save title/body. | URI, `expected_revision`, `markdown`, `operation_id`; optional title. | New or idempotently reused revision and diff. |
| `document.propose_patch` | Propose an edit. | URI, revision, summary and bounded operation/block/text or supported legacy content. | Unapplied proposal/diff for review. |
| `document.apply_patch` | Apply an approved proposal. | Document/proposal URIs, expected revision, operation ID. | Immutable updated revision; stale/unapproved proposals cannot bypass policy. |

### resource: inspect/read issued resources

Model projection uses `id`; canonical execution uses `uri` after host resolution. Neither
accepts an arbitrary repository path. Reads return at most 8192 bytes per page and expose
range/next-offset metadata; model-visible content may be smaller than the IO page.

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `resource.inspect` | Check a resource/representations. | Issued `id` (execution `uri`). | Descriptor and available representations. |
| `resource.read` | Read text or bytes. | Issued ID; optional representation/offset/byte interval. | Bounded page and continuation metadata. |

### artifact: export user-facing results

| Tool | Purpose | Principal inputs | Result and requirements |
| --- | --- | --- | --- |
| `artifact.export` | Publish text, dataset CSV or document/research report output. | Content/name, source dataset, source document/format, or host-bound report composition; optional stable report ID. | Scoped artifact references; requires write/confirmation policy and configured converters for DOCX. |

### visualize: saved graphs and presentation

Uses authorized datasets/resources and the shared relationship contract. Saving a graph
or snapshot does not verify a source claim or causality. With the bundled investigation
app enabled, the native provider advertises `visualize.snapshot` as app-only. See
[MCP](MCP) for visibility and the separate app authorization boundary.

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `visualize.create` | Save a dataset relationship view. | `dataset`, `title`, source/target fields; optional labels/layout/row limit. | Saved projection URI, graph and coverage. |
| `visualize.open` | Reopen saved graph bytes. | `visualization_uri`. | Validated frozen relationship view. |
| `visualize.research_graph` | Inspect research/report evidence links. | `source_uri`; optional block IDs. | Read-only graph of explicit evidence anchors. |
| `visualize.snapshot` | Save a PNG view. | `image_base64` plus saved URI or validated projection. | Immutable PNG/hash/lineage; advertised app-only with the bundled investigation app, subject to host write policy. |

## Investigation cases

### investigate: acquisition, evidence and reports

Requires enabled investigation support, Cozo data storage, resource retention and
authorized sources. Writes bind expected case revisions; reads use case revision and
bounded pages. A connector ID is not a dataset handle. User actor review is app-only.
See [Investigation workspace](Investigation-Workspace) for scopes, paging and evidence limits.

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `investigate.source.list` | Discover allowed connectors. | Optional limit. | Scoped source IDs/metadata. |
| `investigate.case.create` | Start a sourced case. | `title`, `question`, initial source/resource; optional time bounds. | Initial scoped case revision; no automatic analysis. |
| `investigate.case.list` | Find saved cases. | Optional limit/`after_case_id`. | Bounded case list. |
| `investigate.case.open` | Open case summary. | `case_id`. | Metadata/counts and bounded initial context. |
| `investigate.case.items` | Page revisioned case records. | Case ID/revision, `type`; optional cursor/limit. | Sources, statements, actors, analyses, reports or other requested record page. |
| `investigate.source.attach` | Attach a selected source. | Case ID/expected revision and resource or provider ID. | Updated case source revision. |
| `investigate.case.update_scope` | Save requested search-time scope. | Case ID/expected revision and both time bounds. | New scope revision preserving evidence; zero/zero removes time filter. |
| `investigate.document.prepare` | Obtain readable source text. | Case ID/expected revision, `source_id`. | Retained processed representation and limitations. |
| `investigate.log.import` | Parse a declared log page. | Case/revision/source, `format`, `fields`, idempotency key; optional cursor. | Normalized events, source positions, rejected records and continuation. |
| `investigate.collect` | Acquire/reuse a search page. | Case ID/revision, virtual `dataset`; optional filters/cursor/key. | Events, immutable evidence and idempotent collection receipt. |
| `investigate.events` | Inspect event pages. | Case ID/revision; optional entity/relation/time/cursor. | Bounded events and continuation. |
| `investigate.graph.expand` | Inspect a case neighborhood. | Case ID/revision, center entity; optional graph/time limits. | Selected graph projection, not full-case coverage. |
| `investigate.analyze` | Compute declared structural analyses. | Case ID, `analysis`; variant-specific source/path inputs. | Metrics, paths or source-followup suggestions. |
| `investigate.statement.record` | Retain anchored statements/comparisons. | Case/revision/key, analysis kind, source IDs, statements/comparisons. | Source-checked anchors and proposed interpretations in a new revision. |
| `investigate.claim.hypothesize` | Record a hypothesis. | Case/revision, claim ID/text; optional supporting/contradicting evidence. | Proposed claim, not a verified conclusion. |
| `investigate.association.review` | Record an analyst's association decision. | Case/revision/key, actors, kind/decision and relation/comment as needed. | Immutable review history; only the authorized first-party app can invoke it. |
| `investigate.report.compose` | Freeze a case report. | Case ID/expected revision; optional visualization attachments. | Saved document/Markdown/source manifest with separate coverage/review state. |

## Web, providers and verification

### web: public source discovery and acquisition

Network policy, endpoint validation, result sizes and timeouts are host-controlled.
Search candidates are discovery leads; only retained/read source content can support
later evidence assessment.

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `web.search` | Discover public sources. | `query`; optional limit/site. | Bounded candidate records. |
| `web.fetch` | Acquire a public HTTPS body. | `url`; optional `accept`, byte limit. | Retained authoritative body resource plus metadata/preview. |

### openapi: session onboarding

| Tool | Purpose | Principal inputs | Result and requirements |
| --- | --- | --- | --- |
| `openapi.connect` | Admit tools from an already fetched specification. | `spec_resource`. | Anonymous public read-only provider for subsequent session turns; no request/credentials granted by admission itself. |

Configured OpenAPI operations and discovered MCP tools are separate additions, not
extra static definitions in this count. See [OpenAPI providers](OpenAPI-Providers).

### oracle: bounded declared-rule verification

Requires a host-bound session RuleSet/service. Supported domains are bounded placement
games, exact one-variable algebra and Target Hunt. The host supplies state/search policy;
the model cannot submit arbitrary state or increase search budgets. See [SemiOracle](SemiOracle).

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `oracle.ruleset.define` | Establish/correct explicit user rules. | `ruleset_dsl`. | Validated session RuleSet/revision/provenance. |
| `oracle.problem.define` | Admit a Target Hunt map. | `problem_dsl`. | Validated problem/current position. |
| `oracle.action.verify` | Check one move/rewrite. | `action_dsl`. | SATISFIED/VIOLATED/UNKNOWN; only proved transitions advance state. |
| `oracle.goal.search` | Search a declared algebra/maze goal. | No model arguments. | Bounded proof/path without executing it. |

### prediction: inspect verified history

| Tool | Purpose | Principal inputs | Result and requirements |
| --- | --- | --- | --- |
| `prediction.predict` | Inspect retrospective outcome estimates. | Optional `family`, host-issued `candidate_refs`, candidate bound. | Probabilities/uncertainty/history coverage from the configured domain store; cannot submit outcomes or grant learning credit. |

### math and time: bounded utilities

| Tool | Purpose | Principal inputs | Result |
| --- | --- | --- | --- |
| `math.calculate` | Evaluate arithmetic. | `expression`. | Bounded calculation result. |
| `time.now` | Read current time. | Optional `timezone`. | Host time information. |

## Short model-facing examples

These are DSL proposals under an already authorized view. Paths/symbols are illustrative;
graph/resource/dataset IDs must come from this host's actual observations.

```text
open! graph.find
query: "resource lifecycle"
limit: 5
```

```text
open! code.calls
symbol: my_function
path_hint: src/module.cpp
line: 42
direction: both
```

```text
open! dataset.inspect
resource: r1
```

The last example uses `dataset.inspect.resource`; `resource.inspect` instead uses projected
`id`. These tools serve different contracts. For a source file use `repository.read`, not
a fabricated resource URI. See [Model-facing DSL](Model-Facing-DSL).

## Keeping this inventory current

The source catalog owns definitions and canonical schemas; host adapters own availability
and execution. Compare exact names against the catalog after changes, including app-only
entries, and inspect live exposure under the intended profile. Provider-generated tool sets
must be discovered from that deployment rather than copied into a supposedly universal list.

- [Catalog definitions, schemas and profiles](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/tooling/catalog/tool-catalog.cpp)
- [Native provider visibility and dispatch](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/tools/agent/tooling/agent-tool-provider.cpp)
- [Tool adapters by family](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent/tooling/adapters/families)
- [Adding a tool](Adding-a-Tool), [Tool authority](Tool-Authority), [Storage capabilities](Storage-Backends-and-Capabilities)
