# Runtime and thinking

An agent turn is host-scoped and bounded. The runtime selects a thinking mode,
prepares inference, validates structured output, executes approved actions and
emits typed events. Supported modes include ordinary chat, reflective,
deliberate and research-oriented flows.

Reflection and regeneration are bounded. Context pressure can produce a
host-owned continuation checkpoint; continuation re-enters the same driver
with bounded working state rather than creating an unbounded background loop.

The main implementation seams are:

- `common/agent/agent-runtime.*`
- `common/agent/runtime/`
- `common/agent/thinking/`
- `common/agent/contracts/`

See [Agent Runtime Architecture](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-runtime.md) for event order,
budgets, resource lineage and migration notes.
