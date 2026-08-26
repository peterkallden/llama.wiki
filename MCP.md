# MCP

llama-agent has two MCP directions:

- expose approved native agent tools to an MCP client;
- connect to approved external MCP providers through host configuration.

MCP is an integration surface over the existing tool, resource, credential and
event contracts. It does not grant authority, create a parallel runtime or
replace the daemon's session and lifecycle model. Provider selection,
authentication, result limits, timeouts and delegation are host policy.

Stdio and HTTP transports are supported in the current agent tooling. The
remote MCP scheduler remains bounded and its future work includes broader
capability parity and lane-aware inference scheduling.
