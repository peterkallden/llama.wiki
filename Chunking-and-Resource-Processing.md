# Chunking and Resource Processing

Chunking and compaction solve different problems. Chunking makes a large
resource processable; compaction makes existing runtime state smaller for the
model.

```text
resource descriptor
  -> bounded byte range
  -> deterministic text chunk
  -> processor / tool step
  -> parent-linked observation
  -> next range or synthesis
```

The chunker prefers paragraph, table-row, sentence and line boundaries before
using a UTF-8-safe byte limit. Each chunk retains parent identity, offset,
length, overlap and index. One active chunk advances through the existing
session lane; it does not create a second scheduler or source of truth.

Processors resolve media type, enforce source/output limits, retain lineage and
may derive normalized text, document JSON, datasets or page images.
