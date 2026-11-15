# Chunking and Resource Processing

Chunking and compaction solve different problems. Chunking makes a large
resource processable; compaction makes existing runtime state smaller for the
model.

```mermaid
flowchart LR
    A[Resource descriptor] --> B[Bounded byte range]
    B --> C[Deterministic text chunk]
    C --> D[Processor or tool step]
    D --> E[Parent-linked observation]
    E --> F[Next range or synthesis]
```

The chunker prefers paragraph, table-row, sentence and line boundaries before
using a UTF-8-safe byte limit. Each chunk retains parent identity, offset,
length, overlap and index. One active chunk advances through the existing
session lane; it does not create a second scheduler or source of truth.

Processors resolve media type, enforce source/output limits, retain lineage and
may derive normalized text, document JSON, datasets or page images.

## Why chunking exists

Large resources cannot safely be copied whole into a model context. The host
therefore reads a bounded range, creates a deterministic chunk with offsets and
lineage, and lets the active plan decide whether to read the next range or
synthesize from what is already available. The source resource remains
canonical; chunks are bounded views rather than a new memory store.

Processor choice is host-owned. A model can ask for a useful representation,
but cannot select an arbitrary executable or bypass size, media-type, sandbox
or provenance policy.

## Workflow extraction and coverage

Text-window sizing now follows the active model context, instructions, task, output
reservation and safety margin. Omitted `resource_chunk_max_bytes` selects dynamic sizing;
an explicit positive setting is an upper ceiling, not a promise that every model can
accept that chunk. Overlap can shrink with the effective window. A conservative bounded
fallback applies when capacity is unknown.

Workflows opt in with `resource_read_policy: chunked` (the default is
`single_range`). After the host reads an active slice, a tool-free model call
returns up to three exact evidence sentences of at most 768 bytes each, or `no_findings`.
Only a host-validated result advances
the cursor; an invalid quote leaves explicit incomplete coverage and later
slices may still run. The plan resumes at the first missing chunk.

Findings flow into the existing research evidence workspace for assessment
before further acquisition. Final synthesis receives ordered findings and
provenance instead of the full source text. One chunked parent per plan is
currently supported. PDF/OCR text can use this path, while dataset JSON and
tables use structured tools. See [Research and evidence](Research-and-Evidence)
and [Workflow orchestration](Workflow-Orchestration).

The same extraction implementation serves workflow/deliberate and research text reads.
Workflow progress belongs to plan observations; research byte progress belongs to its
revisioned draft. Each turn processes at most 64 workflow resource slices, separately
from ordinary continuation count. Chunk observations have a separate plan-policy ceiling
(default 1024). Persisted ranges bind source fingerprint, effective policy and chunker
version; a changed source or incompatible smaller model requires a new plan.

## Read pages versus model-visible bytes

`resource.read` accepts a requested interval up to 10 MiB but returns pages of at most
8192 bytes, preserving UTF-8 boundaries. Its range metadata distinguishes remaining
requested bytes from remaining source bytes. This IO pagination does not itself analyze
every page. Prompt projection can be shorter again: `source_read_range` describes the
tool read and `model_content_range` the bytes actually shown. `returned_content_complete:
false` supplies the next offset when more text is needed. An entirely omitted observation
is not inspected evidence. Source coverage and extraction completeness remain distinct.

## Implementation references

- [Shared extraction and excerpt validation](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/agent/resource-chunk-extraction.cpp)
- [Current chunk and paging contracts](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-runtime.md#current-resource-chunking-boundary)

- [Portable chunking contract](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/common/resource/resource-chunker.h)
- [Chunker, cache and processing service](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/resource)
- [Host-selected document processors](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/tools/agent/resource/processors)
