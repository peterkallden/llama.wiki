# Failure Model and Recovery

Failures are part of the agent contract. A client should be able to tell the
difference between invalid input, denied authority, a missing object, a
timeout, a network problem, a model-format problem and a conflict in plan
state.

## How are failures represented?

The common failure model provides stable categories including:

- `validation`
- `policy`
- `not_found`
- `timeout`
- `network`
- `execution`
- `model_format`
- `plan_conflict`
- `limit`

A failure may also carry a machine-readable code, runtime stage, tool or step
identity, evidence identity, a retryable hint and a safe human-readable
summary. The repair context is an internal bounded context for the runtime; it
is not a permission to retry or repair an operation automatically.

## What should clients do?

Clients should use the category and code for behavior, and use the safe summary
for display. They should not parse free-form error text to decide whether a
retry is safe. In particular:

- validation and policy failures normally require a changed request or policy;
- not-found failures require a corrected identity or scope;
- timeout and network failures may be retryable, depending on the operation;
- plan conflicts require a fresh version or a new planning decision;
- limit failures require smaller bounded work;
- model-format failures normally require a compatible model or configuration.

Cancellation is represented separately from ordinary failure so a client can
distinguish an intentional stop from an execution error. A failed tool result
also remains an observation that later reflection or planning may consider; it
does not become verified evidence merely because it was returned by a tool.

## What is the recovery boundary?

The runtime may perform bounded structured repair of model output and bounded
continuation of work. Neither mechanism bypasses host authority, tool policy,
scope checks or deadlines. Automatic recovery must produce a new validated
operation, not mutate an already accepted operation invisibly.

## Remaining design decisions

The failure categories and retryable meaning should be versioned as a public
cross-transport contract. The project still needs a complete retry matrix for
each side-effecting tool and a clear mapping from provider, MCP, storage and
transport failures into the common categories.

Related pages: [Structured Generation and Repair](Structured-Generation-and-Repair), [Adding a Tool](Adding-a-Tool), [JSONL Protocol and Daemon API](JSONL-Protocol-and-Daemon-API), and [Security Model](Security-Model).

## Source home

- [Common failure contract](https://github.com/peterkallden/llama/blob/master/common/agent/contracts/agent-failures.h)
- [Runtime result and event contracts](https://github.com/peterkallden/llama/tree/master/common/agent/contracts)
- [Daemon failure projection](https://github.com/peterkallden/llama/tree/master/tools/agent/daemon)
