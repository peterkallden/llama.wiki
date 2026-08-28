# Verification and limitations

The current assurance record describes a conditional beta scope. Many core
contracts, lifecycle paths, authority checks, resource boundaries and
protocol tests are model-free and covered by CTest or focused smokes.

Evidence is still qualified by environment:

- Linux and model-backed Qwen/Nomic coverage require their own environments.
- Docker tests are skipped when the daemon is unavailable.
- OpenAPI live integration coverage is opt-in and depends on external network
  access; local contract/catalog/HTTP tests are the deterministic evidence.
- Model-backed, multimodal, semantic-indexing and long-running stability work
  are separate from deterministic contract assurance.
- A built target is not evidence that its executable test passed.

Use [`Agent Assurance`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-assurance.md) as the source of truth
for dates, commits, test counts and exit decisions.

## How to interpret the status

Verification is strongest where contracts can be tested without a model or an
external service: parsing, scope, policy, lifecycle, bounded execution and
protocol semantics. A successful model-backed smoke adds useful evidence, but
does not replace those deterministic boundary checks. Conversely, a completed
build is not a passing runtime test.

Before using a feature in production, compare the target deployment with the
assurance environment: platform, model/backend, persistent store, sandbox,
network exposure and external provider. Treat any difference as a qualification
to validate rather than an implied compatibility guarantee.
