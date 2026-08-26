# Principles

These principles guide new runtime, tool and integration work.

## Host owns authority

Credentials, capabilities, resource access, network access, filesystem access,
subprocesses and sandbox selection are host decisions. Model output is input,
not permission.

## One runtime, many hosts

Android, web, desktop and daemon integrations should adapt the common runtime.
Transport or UI code must not create a second interpretation of turns, tools or
events.

## Bound every operation

Use explicit limits for context, tool schemas, result sizes, resource ranges,
timeouts, retries, continuation and concurrency. Prefer a safe terminal result
to an unbounded background loop.

## Keep model projections compact

Expose semantic tool contracts rather than host mechanics. Validate and
normalize structured input before dispatch, and keep provider-specific details
behind adapters.

## Make evidence reproducible

Use deterministic model-free contracts for boundaries and report model-backed,
sandbox and long-running behavior separately in the assurance record.
