# Project context graph

The project context graph is a durable map of proposed relationships: which component
depends on another, where a concept appears, or which source supports a claim. It
helps later turns find relevant context without rereading the entire project.
Its entries remain proposals with unverified freshness until their sources are checked.

## Three graphs with different meanings

| View | Authority and lifetime |
| --- | --- |
| Project context graph | Cozo-backed project proposals and their assertion history; caller-supplied evidence references are not independently verified. |
| Source call graph | Live semantic-provider observations of the authorized repository, with explicit coverage limits; see [Source code analysis](Source-Code-Analysis). |
| Investigation/research graph | Case or workspace evidence, source anchors and interpretations, bound to their own revisions; see [Investigation workspace](Investigation-Workspace). |

The shared renderer does not make these evidence types interchangeable.

```mermaid
flowchart TD
    A[Authorized namespace and project] --> B[Find, search and expand proposals]
    B --> C[Small untrusted planning projection]
    B --> D[Explicit graph.source request]
    D --> E[Authorized code, research or investigation tool]
    E --> F[Source observation with its own limits]
    F --> G[Explicit proposal if useful]
    G --> H[Revisioned graph assertions]
    H --> B
```

## Identity, assertions and withdrawal

Nodes retain names and optional repository-relative locations or opaque source
references, rather than copies of files. A provider-qualified `symbol_key` can join
observations of one symbol while retaining their individual locations and revisions.
Without a key, source location and stated revision participate in symbol identity.
Keys are submitted identifiers, so providers must distinguish repositories themselves.

A relation has stable identity from project scope, endpoints and its exact name.
`authored` and `authored_by` are different relations. Repeated proposals add bounded
assertions with separate evidence and rationale; identical evidence reuses its assertion.
Each relation permits up to 64 assertions, then fails explicitly. A retraction proposal
sets `retraction_proposed`, preserving the original rationale and history. It is a pending
withdrawal, not an approved deletion, and blocks further assertions until resolved.

`graph.describe.propose` accepts exactly one existing ID or node descriptor and adds a
sourced description against `expected_revision`, atomically creating/resolving an isolated
node when needed without manufacturing a relation. Descriptions are bounded to 2048 bytes.
Descriptions participate in lookup and planning while retaining prior versions.
Observation, assertion and description histories have explicit paging/truncation.
Full description records expose `text_bytes` and `text_complete: true`: the stored text
is literal and complete, while a surrounding prompt can independently omit records.

The opt-in `comprehension-refresh-v1` method reviews inspected subjects and proposes compact
Purpose/Invariant/Dependencies/Change-hazard notes linked to real source/research material.
Development variants can append these phases after verification. Existing method review,
tool reservation limits and current authority govern maintenance; it starts no autonomous
worker and does not certify freshness. See [Development methods](Development-Methods).

## Read and maintain a graph

1. Use `graph.find` to resolve a name to host graph IDs.
2. Use `graph.search` with at least one endpoint, kind, relation or status filter;
   use `graph.expand` for a neighborhood and `graph.get` for paged history.
3. Follow `graph.source` when you need a current underlying observation. It invokes
   the normal authorized source tool and consumes its own tool-call slot.
4. Propose a description, link or retraction only when the active write policy permits it.

Source reads do not automatically persist or merge observations into the project graph.
Ordinary planning can retrieve a small graph projection when authorized; missing graph
support does not block planning. Under context pressure, retrieval uses the current
request without conversation history, and projection shrinks at node/edge boundaries.
The starter library includes separate graph investigation and maintenance methods.

## Configuration and shared access

The current backend is Cozo, scoped by host namespace and project. A project is required.
The `graph-project` profile permits proposals under the existing memory-proposal policy;
a read profile remains read-only. For external clients, use the running daemon's inbound
MCP endpoint with a token profile bound to the intended namespace/project. Both daemon
and token tool views must expose the operations. Matching IDs on separate stores does
not share a graph; clients cannot override token scope with tool arguments.

For an existing Cozo database, stop older writers before upgrade: opening builds graph
search indexes atomically, and older binaries do not maintain them. Current search still
loads the bounded graph before some filters; the indexes are not a scalability guarantee.

## Source anchors

- [Graph contracts, configuration and operations](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/context-graph.md)
- [Typed graph state](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/context-graph/context-graph.h)
- [Native graph adapter](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/tooling/adapters/families/graph-adapters.cpp)
