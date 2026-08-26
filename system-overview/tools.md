# Tools and capabilities

Tools are host-owned and exposed through a resolved profile. The profile binds
capabilities, policy and the model-facing catalog into an immutable view for a
daemon instance. Client requests cannot select or widen that authority.

Tool families currently cover runtime actions, workspace/developer operations,
data and datasets, memory and plans, resources and document processing, plus
optional MCP providers. Schema normalization and argument validation happen
before dispatch, including on MCP paths.

Relevant code is under `common/agent/tooling/` and `tools/agent/tooling/`.
The host can intentionally expose no tool, a restricted profile or a broader
configured profile; absence is safer than an implicit fallback.
