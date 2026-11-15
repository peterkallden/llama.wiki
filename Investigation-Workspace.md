# Investigation workspace

An investigation case combines retained documents, explicitly parsed logs and configured
Elasticsearch/OpenSearch sources. Its purpose is to preserve what was observed, how it
was interpreted and what remains uncertain across later analyses and frozen reports.
The host owns source access and case publication; models propose analyses and hypotheses.

```mermaid
flowchart TD
    A[Documents and explicit JSONL/CSV imports] --> C[Scoped revisioned case]
    B[Allowlisted search providers] --> C
    C --> D[Retained sources and anchored statements/events]
    D --> E[Deterministic relations and model proposals]
    E --> F[Optional analyst association review]
    F --> G[Immutable case revision]
    G --> H[Frozen report and source manifest]
```

## Evidence and interpretation

Documents use configured PDF/DOCX/OCR processors. Exact UTF-8 quote positions are checked
against retained text bytes. That proves an anchor resolves, not that the statement is
true or OCR reproduced the image faithfully. Uploaded logs become events only through
`investigate.log.import` with an explicit JSONL/CSV mapping; free-form text is not silently
normalized. Search sources expose typed filters over host-mapped virtual datasets, never
arbitrary search DSL, scripts or index administration.

Deterministic relation profiles bind event type, endpoint roles and source event IDs.
Failed authentication remains failure evidence rather than a successful authentication
edge. A relation is evidence of the declared rule, not causality. Actor mentions remain
source-local; name similarity does not merge identities. Hypotheses, narrative comparisons
and source-dependency statements remain labelled model proposals.

## Revision and review flow

Cozo stores case heads and revision history; scoped resources store immutable collected
pages, original documents and processed representations. Mutation requires the expected
revision and an idempotent operation. Validation failure, authorization denial, revision
conflict and storage failure remain distinct outcomes. Reads are bounded and paged;
cursors bind revision and filters, and stale selections are rejected.

The first-party app can record **Same actor**, **Different actors**, an unresolved
identity, or directed relationship decisions. This app-only operation requires host
authorization and a currently acknowledged case/revision. Model or ordinary native calls
cannot impersonate analyst review. Immutable decisions retain host session attribution,
predecessors and retry identity. Conflicting transitive groups fail publication. Original
candidates and mentions remain intact; groups are derived from effective decisions.
Analyst confirmation does not establish independent corroboration or factual causality.

Frozen reports bind an exact case revision, source/processor manifests, limitations and
optional saved visualization snapshots. A separate report index makes them reopenable;
later case changes do not alter their evidence. See [Documents, reports and visualizations](Documents-Reports-and-Visualizations).

## Enable and use

1. Build with Cozo and configure a Cozo data store plus `investigation.enabled: true`.
2. Select the workflow package and configure authorized source IDs, exact index names,
   field/relation mappings and environment-backed credentials. Restart the daemon.
3. Create/open a case, attach authorized sources, then select a declared analysis method.
4. Inspect coverage and source anchors before recording hypotheses or freezing a report.

Document-only cases need no search connector/time window. Search connectors can also
be used without a saved time filter. The nine method families cover identity,
communication, event chains, integration traces, hypotheses, reports, actor relationships,
narrative comparison and document provenance. The current package revision v11 supplies executable
phase graphs with source inspection, optional preparation/acquisition and evidence-bound
follow-up. Its stable filename still ends in `v1.json`; package revision controls semantics.
Pinned v4 remains separate. Older v5/v10 notes describe historical changes; current v11
and report-workflow v12 behavior require their own verification.

The implementation reuses ordinary workflows, data access, resource retention and MCP
Apps. It is not a separate agent engine. Full document/mixed-source model quality remains
an open verification area: the recorded 2026-10-25 model identity-analysis scenario did
not complete successfully, despite passing deterministic checks and a separate retained
Elasticsearch case/report restart/browser scenario.

## Acquisition pages, source identity and saved scope

Connector IDs are distinct from dataset handles such as `d1`. Source-kind schema metadata
projects only authorized connectors, and execution checks live configuration. Unknown
IDs produce validation failure; known unauthorized sources produce policy denial. With
no connector, resource-backed investigation remains possible.

`investigate.collect` stores events, immutable evidence and a `search_collection` receipt
atomically per case revision. Repeating a page reuses its receipt without another query,
write or revision. Issued cursors bind query, source version and scope; retries retain
query parameters/key. A new `idempotency_key` explicitly starts fresh acquisition. Responses
separate published revision from informational current revision and expose more-data,
coverage, next-cursor and reuse state.

Elasticsearch/OpenSearch paging uses live offsets ordered by the configured time field.
It does not pin a point-in-time snapshot; equal timestamps and source changes can affect
boundaries. Exhausted query rows do not imply exhaustive or stable source coverage.

Saved zero/zero time bounds mean no filter. Per-query bounds can temporarily override
that filter. `investigate.case.update_scope` saves a requested window against the expected
revision, preserves earlier evidence/reports and resets search completeness. Changed
filters cannot reuse incompatible page cursors. Acquisition can begin from a machine,
another identifier, time-only or a bounded unfiltered page; a person is not required.

Selected-case context refreshes along the same plan's successful publication chain;
external writes cause conflict rather than automatic rebase. UTC formatting retains
original epoch evidence and unknown-time limits. A selected graph neighborhood and
case-wide relation count remain different coverage measures.

Report workflow v12 can compare/update requested scope and compose a new revision, with
declared review mutations for unfinished work. No-change updates/repeated reads remain
bounded. Saved, coverage-limited and review-approved are independent report states; see
[Synthesis and review](Synthesis-and-Review).

## Source anchors

- [Investigation contracts, setup and dated verification](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-investigation.md)
- [Configured method package](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/examples/agent-investigation-workflows-v1.json)
- [Workflow orchestration](Workflow-Orchestration), [Host verification and repair](Host-Verification-and-Repair)
