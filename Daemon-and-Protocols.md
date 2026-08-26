# Daemon and protocols

The daemon is a host adapter around the same runtime. It provides lifecycle,
configuration discovery, readiness/status, sessions and operations, logging,
authentication and protocol adapters.

The concrete interfaces are documented in [JSONL Protocol and Daemon API](JSONL-Protocol-and-Daemon-API)
and [HTTP/SSE API](HTTP-SSE-API). This page remains the deployment and
architecture overview.

Supported or documented surfaces include:

- foreground stdio JSONL;
- TCP and Unix-socket JSONL;
- inbound and outbound MCP, including stdio and HTTP modes;
- an HTTP command/upload adapter with fetch-based SSE events;
- systemd and container deployment examples.

The web adapter is deliberately not a second agent host. It translates browser
requests and events to the daemon boundary, where semantics and authority stay
centralized.

Start with [`docs/agent/agent-daemon-usage.md`](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-daemon-usage.md)
and the copyable files in [`docs/examples`](https://github.com/peterkallden/llama/tree/master/docs/examples).
