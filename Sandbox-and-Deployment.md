# Sandbox and deployment

The project supports local execution plus Docker/Podman, Kubernetes and
optional LXC sandbox backends. Backend selection is host-owned and capability
checked; a missing or incompatible required backend fails closed rather than
silently granting equivalent host access.

For containers, persist only the intended model, configuration, data and log
mounts. The packaged image uses `/models`, `/etc/llama-agent`,
`/var/lib/llama-agent/data` and `/var/log/llama-agent` as documented mounts.

Read [`Agent Sandbox Workspaces`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-sandbox-workspaces.md) and
the daemon deployment section before exposing a daemon to a network.
