# Workflow orchestration

A workflow is a host-approved method compiled into the existing plan. The
host resolves semantic `required_capabilities`, optional capabilities and
`required_context` before offering a route. Optional tools become part of
the route fingerprint only when they are available. A model selects within
this envelope; it does not expand it.

## Bounded graphs and search

Workflow graphs declare a start state, terminal states and transitions with
costs. A transition invokes a route-authorized tool or a bounded
`model_choice`. Import validation checks identifiers, argument templates,
terminal structure and reachability. At execution time bounded Dijkstra
search (A* with zero heuristic) selects the least-cost declared path.

```mermaid
flowchart LR
    A[Goal and available host context] --> B[Resolve eligible workflow]
    B --> C[Compile capability envelope and graph]
    C --> D[Bounded path proposal]
    D --> E[Ordinary validated plan steps]
    E --> F[Typed tool observations]
    F --> G[Declared continuation or final synthesis]
```

Model-choice nodes receive candidate IDs from previous observations, or an
explicit host choices list. JSON-pointer bindings carry observed values into
later arguments. Missing required data fails validation; the model cannot
fill it with an invented URL or identifier.

Dataset workflows use a bounded dataset A* adapter to materialize verified
operation steps. After a tool yields typed datasets, only declared
`continuation_workflow_targets` are recompiled. The host attempts this handoff
once per execution, preserves completed steps and makes final synthesis wait
for appended work. Joins require two distinct scoped dataset identities.

## Starter methods and acquisition

Daemon startup imports the starter workflow library through the ordinary
package path. Methods cover dataset analysis/quality/joins, repository work,
resource analysis, web research, OpenAPI onboarding and configured OpenAlex
research. Package scope remains distinct from the scope of an instantiated plan.

OpenAlex full-text acquisition uses a bounded model choice between available
abstract and PDF routes; the host binds the observed PDF URL. Chunked text
reading yields before synthesis and later supplies verified findings. Dataset
JSON and tabular results use structured operations rather than text chunking.

Read-only memory tools may remain ambient within a route when the host catalog
provides them. Memory writes still require the route and memory policies.
Cognitive activity labels describe thinking progress; they do not replace
this execution envelope.

## Source anchors

- [Workflow graph, routes and starter library](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-workflows.md)
- [Planning](Planning), [Thinking modes](Thinking-Modes), [Research and evidence](Research-and-Evidence)
