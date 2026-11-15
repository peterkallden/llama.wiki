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

## Methods, selection and verification

A blueprint can exist without an executable workflow. Under `preferred` policy, an
eligible standalone blueprint supplies its method outline and constraints to the shared
model planner; the resulting concrete task retains provenance. It does not create a new
reusable workflow. Under `required`, missing executable workflow remains a rejection.
Production selection does not use lexical blueprint fallback. Standalone methods now
participate in the existing family-selection path, rather than bypassing it.

Executable graphs may map original blueprint phases to transitions through `phase_bindings`.
Those mappings preserve method intent without making an outline execution evidence.
Later transitions may request model arguments through the same grammar/validation path;
host templates and observed bindings remain protected. An `optional_availability` branch
can disappear when its capability is absent, while a selected acquisition can still be
mandatory. Runtime selection and automatic plan resume now use shared host logic.

Workflows can prefer deliberate/research thinking and declare before-tool, after-tool
and before-answer checks. Dataset result contracts bind interpretation, actual operation,
output and mandatory claims to one step. See [Host verification and repair](Host-Verification-and-Repair).
One successful tool is not sufficient to mark the user's task verified.

`limits.max_continuations` also bounds linked-workflow handoffs (default 2, maximum 16).
Only actual transitions consume this count; an inapplicable/exhausted alternative does
not. Exhaustion with applicable mandatory work preserves linked work pending and no final answer.
It does not silently treat acquisition as completed analysis. Configured `bootstrap.libraries`
provide immutable host/namespace/project methods; see [Agent packages and bootstrap](Agent-Packages-and-Bootstrap).

## Grounded entry, recovery and review

An automatic lookup route missing an observed record identity can return
`selection.decline`, excluding that route and selecting discovery within a bounded retry.
It is never an executable tool. Deterministic entries use observed/static bindings without
another argument generation; conflicting/missing host inputs fail. Route selection sees
the complete goal, criteria and terminal outcomes, rather than only its first operation.

Declared `failure_terminal_state` and `handled_http_statuses` can make an expected read
failure a source limitation. The call stays failed; a host-owned terminal observation
can permit a specific recovery link. Candidate-array links bind observed IDs and exclude
attempted identities. `max_uses` bounds a link across persisted history. A missing full-text
URL is a separate model-choice terminal, not an invented HTTP failure.

Binding lifetime is explicit: execution constraints survive handoff, while static/selected
entry values belong to their route and are dropped before constructing the next entry.
The binding, handoff history, next entry and final-response dependency commit together,
so restart does not repeat selection or reuse the previous candidate accidentally.

Terminal `review_only` choices permit declared additional evidence and explicitly opted-in
mutations of unfinished work. `x-agent-progress` can declare a boolean no-change field;
only a complete successful false observation blocks an identical action. Reconsideration
is bounded and never closes mandatory work. See [Host verification](Host-Verification-and-Repair).

Current starter v49 adds [phased development methods](Development-Methods) and hypothesis
inquiry. The latter performs initial and challenge acquisition using the same authorized
source type, with source assessment still required. These definitions remain JSON methods
over the existing runtime, not new schedulers.

## Source anchors

- [Workflow graph, routes and starter library](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-workflows.md)
- [Planning](Planning), [Thinking modes](Thinking-Modes), [Research and evidence](Research-and-Evidence)
