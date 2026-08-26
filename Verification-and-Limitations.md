# Verification and limitations

The current assurance record describes a conditional beta scope. Many core
contracts, lifecycle paths, authority checks, resource boundaries and
protocol tests are model-free and covered by CTest or focused smokes.

Evidence is still qualified by environment:

- Linux and model-backed Qwen/Nomic coverage require their own environments.
- Docker tests are skipped when the daemon is unavailable.
- Model-backed, multimodal, semantic-indexing and long-running stability work
  are separate from deterministic contract assurance.
- A built target is not evidence that its executable test passed.

Use [`Agent Assurance`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-assurance.md) as the source of truth
for dates, commits, test counts and exit decisions.
