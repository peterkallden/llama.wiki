# Documents, reports and visualizations

These workspaces turn bounded tool/research results into retained artifacts that users
can reopen and edit. The architecture separates evidence snapshots, published content
revisions, local editing drafts and model review proposals, so editing prose does not
silently change what was observed.

For the application view map and practical user flow, see [Web client](Web-Client).

## Frozen report composition

```mermaid
flowchart LR
    A[Authorized research or case evidence] --> B[Freeze snapshot and fingerprint]
    B --> C[Bounded section generations]
    C --> D[Validate source handles and coverage]
    D --> E[Structured report and deterministic Markdown]
    E --> F[Optional DOCX processor]
    E --> G[Publish manifest last]
    F --> G
    G --> H[Reopen exact saved revision]
```

Research report sections use one frozen evidence view, host handles and declared section
profiles. Required `no_findings`, missing source coverage, contradictions and relevant
omissions keep report coverage incomplete. A valid reference establishes provenance;
it does not prove the generated claim. Resume restores validated typed section results
and reconciles continuation markers without duplicating completed sections.

`artifact.export` publishes structured JSON, Markdown and optional DOCX against the same
snapshot. A manifest written last marks complete publication. Retry verifies retained
bytes before reuse; a format-only export preserves content revision. The bibliography
retains original/final URLs, saved resources, retrieval/hash metadata and bounded executed
query provenance, without credentials. The final conversational status reflects returned
coverage rather than generating the report again.

## Document editor and review

The first-party MCP App `ui://llama-agent/apps/document-editor` supports saved reports,
new user documents and explicit TXT/Markdown/DOCX import. Import preserves the original
resource and converter limitations. PDF/OCR is not an editable document format here.
Title and body save together through immutable revisions and an expected-revision check.
A conflict retains the local draft; retry uses the same operation identity.

Save makes no model call. Sending chat while editing first saves and binds that revision
and selected blocks; the host creates an authorized Markdown reading projection with
source lineage and enforces actual reading before synthesis. Save-and-review queues an
ordinary agent turn. The agent may propose a bounded block patch; explicit user acceptance
applies it against the current revision. Changed blocks remain unreviewed, even when
their old citation links are kept. Accepted model prose does not inherit factual support.

Browser queues and late callbacks bind session epochs and turn IDs. Draft storage keys
bind session, provider, document and base revision. The sandboxed app delegates local
storage/downloads to the web host. Its write permission is specific to the acknowledged
first-party app and opened document, rather than a generic write grant to every MCP App.
The embedded bundle must be built to advertise the editor; see the source build guide.

## Shared relationship views

`visualize.create` authorizes a dataset, executes a bounded deterministic query and saves
a validated relationship projection as a scoped resource. `visualize.open` reopens those
bytes without rerunning the query. The current dataset renderer reads at most 100 rows
and exposes truncation/coverage. `visualize.snapshot` retains a checked PNG with lineage
to its graph; explicitly attached snapshots may appear in frozen investigation reports.
The report viewer verifies hashes and uses normal authorized resource downloads.

Code calls, project graph, research evidence and investigation cases use the same
relationship renderer but preserve their own semantics. Live code graphs are transient;
saved dataset graphs and frozen report figures have independent resource identities.
Snapshot layout and proximity are presentation, not evidence of a causal relationship.

## Source anchors

- [Document lifecycle, app authorization and build](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/document-editor.md)
- [Report workflow and publication](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-workflows.md#report-composition)
- [Persistent research and visualization](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-runtime.md#persistent-research-and-visualization)
- [Investigation report/figure contracts](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-investigation.md#dataset-visualizations)
