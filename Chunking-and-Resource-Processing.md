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

## Source home

- [Portable chunking contract](https://github.com/peterkallden/llama/blob/master/common/resource/resource-chunker.h)
- [Chunker, cache and processing service](https://github.com/peterkallden/llama/tree/master/tools/agent/resource)
- [Host-selected document processors](https://github.com/peterkallden/llama/tree/master/tools/agent/resource/processors)
