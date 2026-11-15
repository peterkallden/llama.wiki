# Model-facing DSL

The host can project the same canonical tool and plan contracts into `json`
or `dsl`. The compact DSL reduces nested serialization work for the model;
the parser reconstructs the ordinary typed arguments and plan before schema,
binding, route and permission checks run.

```mermaid
flowchart LR
    A[Resolved tools and JSON schemas] --> B[Flat model-facing fields]
    B --> C[Model DSL proposal]
    C --> D[Schema-aware normalization]
    D --> E[Canonical plan and arguments]
    E --> F[Host validation and execution]
```

## Tool call and plan examples

```text
open! data.aggregate
dataset: $inspect.dataset
group_by: region
measure: sum amount total_amount
measure: count "*" order_count
```

`x-agent-flat` schema annotations define repeatable directives and positional
slots. `measure: function=sum column=amount as=total_amount` is the equivalent
named form. Ordinary nested schemas use dotted/indexed paths such as
`operations[0].column: amount`. Scalar arrays accept repeated lines,
comma-separated values or bracketed lists. Quote string values containing
commas or whitespace, and omit unset fields. Undeclared fields are rejected.

```text
plan goal="Aggregate selected rows"
step as=inspect | open! dataset.inspect
resource: r1
step as=summary | open! data.aggregate
dataset: $inspect.dataset
measure: sum amount total_amount
```

Steps are sequential; `$alias.field` refers to an earlier result. The host
resolves real typed bindings rather than trusting a model-created identifier.
For workflow actions, grammar is compiled from eligible tools and fields;
host-bound dataset arguments are excluded from model selection. Optional
`null` becomes omission; an empty string is still a value.

## Selection and reflection

The sampler grammar now comes from the projected input schema: scalar types,
required fields, enum/const values and declared alternatives constrain generation.
Ordinary scalars occur once; generation uses schema property order, while the parser
retains compatible older orders. Host-bound fields and their required entries are
removed before projection and restored only by host binding. Bounded object arrays
use contiguous indexes when the grammar supports their shape; codec validation covers
other shapes. Invalid/oversized grammar fails before inference.

When multiple workflow operations are eligible, the runtime first presents a purpose-only
tool choice, then generates arguments against just the chosen contract. One eligible
operation skips choice. Route/blueprint/workflow selectors use local `selection.*` control
forms in DSL mode, not newly registered tools. Dataset and column enums come from scoped
inventory and host bindings; final validation checks the dataset actually selected.
Sampling still cannot establish source freshness, authorization or semantic correctness.

Set `tool_output_format: "dsl"` on a model profile or use
`--tool-output-format dsl` for the foreground CLI, whose default is DSL.
`json` selects native structured output. Legacy `native`, `jsonl` and
`compact_dsl` values remain accepted when loading older settings.

Reflection follows the same effective dialect. Ordinary answer review uses a
bounded, lean review contract; host-required fields, tool authority and repair
semantics remain shared with JSON. This is a model-output codec, separate
from the daemon's JSONL request/event transport.

## Deferred values and host bindings

`$alias.field` can defer scalar or structured values from an earlier step. The parser
records the producer dependency; execution validates the actual observed value's type
and bounds. Model-owned fields are checked before host materialization. For example,
model `resource.read.id` becomes execution `uri`; that canonical call is checked against
the execution schema rather than incorrectly checked again as model output.

Continuation planning can use `phase pN` and failed-step `repair=r1` handles issued by
the host. They do not grant authority or become persistent model-selected identifiers.
Native and DSL paths retain the same semantics. HTTP can use an explicitly logged text
fallback for supported DSL operations, with local validation and bounded regeneration;
see [HTTP inference](HTTP-Inference).

## Source anchors

- [Output dialect and repair contract](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-repair-contract.md)
- [Compact contracts and model projections](Compact-Contracts-and-Model-Projections)
