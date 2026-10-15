# Learning and Behavioral Reuse

`llama-agent` can turn useful outcomes from a turn into durable, reusable
knowledge. This is deliberately a controlled learning path, not an instruction
to save everything the model says.

## What can be learned?

The runtime can propose a memory candidate from a completed turn, or accept an
explicit candidate supplied by the user or host. Candidates may describe facts,
preferences, decisions, constraints or procedures. A procedure is a reusable
way of accomplishing a task; it is not executable code and it does not grant
new capabilities.

## How does learning work?

The host-owned learning path answers the following questions in order:

1. Is there a candidate at all?
2. Is its shape, confidence and expected reuse within the configured bounds?
3. Does it have valid evidence, provenance and scope?
4. Does the memory policy accept it, identify it as a duplicate, or find a
   conflict?
5. If it is accepted, where should it be stored?

An explicit memory capture requires confirmation before persistence. A model
proposal cannot claim user provenance by itself. Learning failures are reported
as a safe learning outcome and do not turn an unsuccessful extraction into
durable knowledge.

## Scope and lifecycle

Learned memory is never global by default. It is session-scoped when no project
is present and project-scoped when a project is bound. The stored record keeps
the originating turn, plan, evidence and learning signal where available.

Procedure memories begin as candidates. After a bounded number of verified
uses, a sanitized procedure may be promoted to a reusable blueprint. The
blueprint is still filtered by scope, assumptions, constraints and available
capabilities before it can be selected for a later turn.

An imported or bootstrapped blueprint also carries an immutable source revision.
Bootstrap normally derives it from the package name and version. Selection or
resume can require the expected revision, declining a stale blueprint before
the model is asked to choose it. This binds the reusable structure to the
package it came from; a separate tool-catalog revision remains future work.

## Temporal facts and historical retrieval

Reusable memory now distinguishes registration time (`created_at`) from optional
observation time and validity. Versioned metadata stores `observed_at`,
`valid_from` and `valid_to`; validity is the half-open interval
`[valid_from, valid_to)`. Missing endpoints remain unknown. In-memory, SQLite
and Cozo implementations preserve the fields through the normal metadata path.

A `supersedes` relation points from a new record to the replaced record and
must remain in the identical scope; cycles are rejected. `memory.search`
accepts `as_of` (Unix seconds) and `history`. Current search excludes future,
expired and already-superseded facts; history includes expired/superseded
records while still excluding not-yet-valid facts. Temporal filtering runs
before ranking, whose recency uses observation time when available.

Conversation turns/checkpoints live in scoped resources, separately from these
memories. A session summary does not automatically become reusable memory or
override exact user instructions. See [Context budgets and compaction](Context-Budgets-and-Compaction)
and [memory design](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-memory.md).

## Learning outcomes visible to clients

Learning is asynchronous from the user's point of view: a completed answer
does not necessarily mean that new durable knowledge was created. Clients
should display the learning decision when they expose learning controls, and
should distinguish `accepted`, `duplicate`, `conflict`, `rejected` and
`awaiting_confirmation`.

Learning never expands the active tool profile or authority. A remembered
procedure can influence planning, but the host still validates every resulting
plan and tool call.

## When reuse is not enough: offline model adaptation

Memory and reusable procedures are the default answers to a missing fact or a
repeatable method. A repeated, verified model-behaviour problem can instead
become a host-controlled adaptation candidate. That path is explicitly
offline: bounded evidence is qualified and redacted, an external worker may
train an artifact, evaluation gates it, and an operator must explicitly
activate any resulting adapter.

The daemon never lets a model choose its own training data, start training or
promote an artifact during a turn. See [Model adaptation](Model-Adaptation)
for the evidence, privacy and promotion rules.

For a narrow, host-verifiable behavioural contrast, FlyDelta is a separate
nearline path: it searches a reversible sideband rather than training adapter
weights. A project-compatible direction may be reused as a bounded challenger,
and policy mode can stage a progress-only canary; neither action activates a
model change. See [FlyDelta sideband learning](FlyDelta-Sideband-Learning).

## Remaining policy decisions

The runtime provides the learning and validation seams, while the host or
application still needs to define the user experience for reviewing, revoking,
deleting and exporting learned knowledge. Those operations must preserve
scope, provenance and auditability.

Related pages: [Persistence](Persistence), [Compact Contracts and Model Projections](Compact-Contracts-and-Model-Projections), and [Security Model](Security-Model).

## Source home

- [Learning and blueprint-selection implementation](https://github.com/peterkallden/llama/tree/master/common/agent/learning)
- [Learning-signal contract](https://github.com/peterkallden/llama/blob/master/common/agent/contracts/agent-learning.h)
- [Memory policy and durable stores](https://github.com/peterkallden/llama/tree/master/common/memory)
