# Adding a Tool

This guide describes how to add a semantic tool without coupling the model or
common runtime to host-specific mechanics.

## Before you start

If the behavior is platform-independent, start with a common semantic contract.
If it touches the OS, credentials, filesystem, network or sandbox, keep that
implementation in a host adapter.

## The tool path

```text
semantic contract
      ↓
host adapter / implementation
      ↓
capability and policy
      ↓
registry / provider
      ↓
catalog and model projection
      ↓
validated execution
      ↓
typed result / observation / artifact
```

## 1. Define the semantic contract

Decide what the tool means, not how the host performs it. Define:

- stable tool name and family;
- concise description for model selection;
- bounded input schema and required fields;
- typed success result;
- typed failure classes and safe summary;
- scope, resource and capability requirements;
- size, timeout, cancellation and side-effect limits.

The contract should be useful to CLI, daemon, Android, web and MCP hosts. Do
not expose raw paths, credentials, process handles or host implementation
details as the model-facing API.

## 2. Implement the host adapter

Put portable contracts and semantics under `common/agent/`. Put OS, network,
credential, subprocess, storage or sandbox mechanics under the appropriate
host-facing area in `tools/agent/` or a provider adapter.

The adapter must:

- validate the resolved authority and scope;
- resolve resource references through the host;
- enforce bounds before doing work;
- honor cancellation and deadlines cooperatively;
- return typed results, artifacts and provenance;
- avoid writing secrets or raw unbounded payloads into traces.

For asynchronous tools, use the existing pending-operation seam rather than
creating a second queue or scheduler.

## 3. Register and expose it

Register the tool through the existing provider/registry path, then ensure the
host profile and capability policy decide whether it is effective. The order is
important:

```text
registered
  -> host allowed
  -> configured profile
  -> effective tool view
  -> family/catalog projection
  -> model-visible schema
```

Registration does not grant authority. Family indexes and compact schemas must
be generated only after policy filtering.

## 4. Validate at execution

The host validates the model proposal again when it is executed. Check the tool
name, schema, scope, references, backend capability, timeout and side effects.
Reject unknown tools, invalid references, incompatible backends and client
attempts to widen authority. A model-visible tool description is never a
permission token.

If the tool produces a value for a later plan step, return a typed field that
can be referenced through the existing binding contract. If it creates a
resource or artifact, retain parent identity and provenance.

## 5. Add evidence

At minimum, add:

1. a model-free contract or adapter test;
2. validation tests for unknown, malformed, out-of-scope and oversized input;
3. success, failure, timeout and cancellation coverage where applicable;
4. a smoke for the host/provider path;
5. an integration test for the model-facing projection when the schema matters.

Keep deterministic contract tests separate from model-backed quality tests and
from external sandbox or provider availability.

## Native, MCP and provider tools

Native tools and remote MCP tools may have different mechanics, but they share
the same semantic and authority boundary. An MCP adapter must not bypass the
resolved host tool view, credentials policy, result limits or event contract.

The main implementation areas are `common/agent/tooling/`,
`tools/agent/tooling/`, `tools/agent/mcp/` and the relevant adapter family under
`common/agent/tooling/adapters/`.

## Checklist

- [ ] Contract is semantic and platform-neutral.
- [ ] Input, output and failure shapes are bounded and typed.
- [ ] Authority, scope and capabilities are host-validated.
- [ ] Model projection is compact and contains no secrets.
- [ ] Resources and artifacts retain provenance.
- [ ] Cancellation, deadlines and side effects are defined.
- [ ] Native/provider/MCP paths reuse the same semantics.
- [ ] Model-free tests and relevant smoke coverage are added.
