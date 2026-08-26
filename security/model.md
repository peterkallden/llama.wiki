# Security model

The host owns credentials, resource authorities, capabilities, profiles and
transport authentication. A client or model cannot override these at the
daemon boundary. Tool arguments, resource locators and references are bounded
and validated before execution.

Treat the following as untrusted:

- model files and model output;
- user prompts and uploaded resources;
- remote MCP providers and their returned content;
- network peers and browser clients;
- workspace commands and generated artifacts.

Network access, filesystem access, subprocesses, memory scope and sandbox
backends must be explicit host configuration. Remote MCP and agent-to-agent
delegation are opt-in and should use authentication plus bounded result sizes,
timeouts and provider policy.
