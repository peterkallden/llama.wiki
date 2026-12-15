# Research and Evidence

Research is a bounded evidence-acquisition loop, not a special MCP tool and
not a second planning or persistence system.

```mermaid
flowchart LR
    A[Knowledge gap] --> B[Research task]
    B --> C[Source]
    C --> D[Evidence]
    D --> E[Comparison]
    E --> F[Synthesis]
    F --> G[Verification]
```

The outer plan owns the objective and eventual interpretation. The research
workspace owns gaps, task ordering, sources, evidence, coverage and
bounded synthesis context. It can now persist chat drafts and published project revisions.
The controller selects host-approved acquisition
tools; answer verification may reopen the same workspace once when evidence is
insufficient. Sources preserve resource, memory and provenance references.

## How an answer becomes grounded

Research begins with a declared knowledge gap in the active plan. The
controller chooses an already authorized acquisition tool, records the source
and its scope, extracts bounded evidence, compares evidence where needed, and
asks the verifier whether the answer is adequately supported. If support is
insufficient, the same bounded workspace may reopen one gap; it does not create
an unrelated background research process.

A source, tool result or model summary is not automatically verified evidence.
The runtime keeps provenance and confidence separate so a later answer can say
what it knows, what it inferred and what remains uncertain.

## Host-read chunks become evidence

An explicitly chunked text-read workflow yields after obtaining a parent-linked
text resource. The host reads bounded byte windows and sends one slice to a
tool-free extractor. The extractor returns `no_findings` or a task-relevant
set of up to three exact evidence sentences, each bounded to 768 bytes. The host validates
each excerpt against the slice
before recording a finding or advancing coverage; invalid output and process
chatter do not count as processed text.

Completed findings retain source/range provenance in plan observations and
are attached to the existing research workspace if reflection requests further
research. The assessor checks them against open gaps before scheduling more
acquisition. A quote match establishes source grounding, not the truth of the
source or completeness of the answer. Synthesis and comparison remain separate.

PDF text extraction may fall back to bounded sequential OCR only when the host
has configured a page renderer, Tesseract and a nonzero page cap. Partial
coverage is explicit. The current chunk continuation tracks one parent resource
per plan; structured dataset results remain dataset operations.

See [Workflow orchestration](Workflow-Orchestration) and the
[workflow design](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-workflows.md).

## Source selection, candidates and partial answers

The host can supply a model-based operation selector using authorized families, operation
descriptions and the selected argument contract. Explicit source requests come from the
original/current user questions and are resolved against registered provider identities;
unavailable sources must be disclosed. The current path can expose multiple named sources,
without inventing aliases or keyword-to-provider rules. Hosts without this selector keep
their legacy adapter, so this is not a claim of uniform selection behavior in every embedding.

Collection hits remain discovery candidates until their real provider identity is selected
and materialized. Candidate and source limits are separate. Lookup needs a user-grounded
or host-observed ID. Abstract evidence remains abstract-level; successful metadata/search
does not establish full-text reading or agreement. Bounded model assessment and comparison
must establish semantic relevance before coverage is credited.

`hypothesis-inquiry-v1` provides an initial acquisition and a separate challenge using
the same available source type. It encourages alternatives and limitations, but two
successful transitions alone do not establish support/contradiction. Cross-source assessment
and host embeddings with legacy assessment remain qualified. See [Workflow orchestration](Workflow-Orchestration).

A bounded partial answer is possible with retained source-backed evidence and closed
mandatory work. Research still records incomplete coverage and its original stop reason;
policy denial, cancellation and execution errors do not become partial success. See
[Synthesis and review](Synthesis-and-Review) for acceptance and display semantics.

## Persistent research and publication

Research identity is project-owned when a project is active and session-owned otherwise.
Each chat retains its own draft against a published revision. Backend compare-and-swap
publication rejects stale drafts without discarding them; `research.workspace.publish`
is confirmation-gated. Resume retains cumulative history and grants only a new bounded
increment for the current turn, rather than resetting consumed work to zero.

The host preparation/checkpoint/persistence path is now shared by the daemon and Android.
SQLite implements research draft/revision indexes, while immutable payloads remain in
the resource store. Android's persistent catalog/blobs complete that composition; this
does not grant Cozo-equivalent analytical tools. See [Storage capabilities](Storage-Backends-and-Capabilities).

Routing and continuation preserve draft identity/base revision and the latest checkpoint,
including after answer verification/reopening. Only daemon persistence advances the draft
revision. Text acquisition checkpoints each analyzed chunk and first-new-byte offset
together; overlap remains read-only context. Source/task/representation/policy changes
invalidate the position. Selection, assessment, comparison and extraction reserve their
completion limits before inference, including failed attempts; these are conservative
budget reservations, not measured decoded-token totals.

The typed continuation position can name bytes, rows, pages or provider cursors, but only
research text bytes are connected to this durable draft path. Structured records must be
assembled within read/tool bounds before parsing; incomplete fragments are not evidence,
and their page collection is not yet resumable through this contract.

Saving/promoting evidence retains authorized narrower-lived source bytes at chat/project
scope with lineage and byte ceilings. Publication does not give readers access to an
otherwise private original. Published revisions and draft resources remain immutable.

Saved reports freeze workspace/evidence identity and have independent section and report
coverage. Their graph uses explicit anchors, not inferred prose links. See
[Documents, reports and visualizations](Documents-Reports-and-Visualizations) and
[Investigation workspace](Investigation-Workspace) for separate case-based analysis.

## Implementation references

- [Research contracts, controller and verifier](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent/thinking/research)
- [Research thinking phase](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/common/agent/thinking/phases)
- [Resource processing boundary](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/resource)
