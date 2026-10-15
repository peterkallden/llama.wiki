# Planning

Workflows now support bounded host-owned graphs, capability-based route
compilation, A* proposals and declared dataset continuations. Their steps
execute through the same plan and typed observations described here. See
[Workflow orchestration](Workflow-Orchestration) for graph ownership,
model-choice nodes, bindings and starter methods.

## Provider dataflow stays explicit

An integration can describe a useful relationship without becoming a hidden
workflow. For example, an OpenAPI collection operation may advertise a matching
item operation. A deliberate plan must still show the ordered dataflow:
`list/search -> choose or bind identifier -> get item`. The host validates that
a dynamic identifier binding is produced by a preceding compatible step; it
does not derive URLs or issue a second request because an API relation looked
plausible.

This matters for reproducibility, authority and user review. API pagination,
collection-to-item traversal and dataset materialization remain bounded
host-side consequences of named plan steps. Research has a separate acquisition
controller and does not silently execute these relations; it needs an explicit
research adapter or a handoff to the deliberate plan. See [OpenAPI
Providers](OpenAPI-Providers) and [Research and Evidence](Research-and-Evidence).

Planning concepts are related but not interchangeable:

| Concept | Purpose | Execution identity |
| --- | --- | --- |
| Family | Bounded catalog namespace used to stage tool exposure. | None |
| Workflow | Compact recipe and optional slots for composing operations. | None; expands to a plan |
| Blueprint | Host-owned reusable task template with intent, constraints and success criteria. | Instantiated into a plan |
| Procedure | Durable learned or curated guidance. | None; never grants authority |
| Plan | Active turn-specific execution structure. | Yes |
| Observation | Typed result or evidence attached to work. | Belongs to the plan/research context |

The normal path is:

```mermaid
flowchart LR
    A[Request] --> B[Select tool families]
    B --> C[Optional workflow]
    C --> D[Ordinary plan]
    D --> E[Host validation]
    E --> F[Execution]
    F --> G[Observations]
    G --> H[Review]
```

Workflow, blueprint and procedure must not become parallel execution models.
The plan owns the active turn's identity; research owns its temporary gaps,
tasks, sources and evidence inside the same bounded turn context.

## How planning stays controlled

A workflow is only a compact suggestion for composing already authorized
tools. A blueprint is reusable host-owned task structure. A procedure is
curated or learned guidance. None of them directly executes work. The runtime
turn instantiates an ordinary plan, validates its constraints and bindings, and
records each outcome as an observation before a later step can use it.

This prevents a model from inventing invisible dependencies or treating a text
alias as a durable object. If a plan revision is stale or a required observation
is absent, the runtime returns a conflict or validation outcome rather than
continuing with guessed state.

## Source home

- [Plan contracts, policy and scheduler](https://github.com/peterkallden/llama/tree/master/common/plan)
- [Runtime planner contract](https://github.com/peterkallden/llama/blob/master/common/agent/runtime/agent-planner.h)
- [Plan orchestration and package setup](https://github.com/peterkallden/llama/tree/master/tools/agent/runtime)
