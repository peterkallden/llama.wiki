# Security

Use this area to understand which layer makes a security decision and what a
deployment must configure. `llama-agent` does not treat a model answer, a
client request or an external tool response as authority.

Start with [Security Model](Security-Model) for the request-to-execution flow.
Then use the following pages for the specific boundary in question:

| Question | Page |
| --- | --- |
| Who is trusted and where is authority checked? | [Trust Boundaries](Trust-Boundaries) |
| Which tools may run and why? | [Tool Authority](Tool-Authority) |
| How are secrets kept out of prompts and logs? | [Credentials and Secrets](Credentials-and-Secrets) |
| How are files, uploads and artifacts contained? | [Resource Security](Resource-Security) |
| How are external and delegated MCP calls bounded? | [MCP Security](MCP-Security) |
| How is durable data scoped and protected? | [Persistence and Data Protection](Persistence-and-Data-Protection) |
| How is a daemon exposed safely? | [Network Security](Network-Security) and [Deployment](Deployment) |
| How are tools isolated from the host? | [Sandbox and Deployment](Sandbox-and-Deployment) |
| Which evidence is safe to record? | [Logging and Tracing](Logging-and-Tracing) |
| What threats and assurance gaps remain? | [Threat Model](Threat-Model) and [Verification and Limitations](Verification-and-Limitations) |

The repository-wide [`SECURITY.md`](https://github.com/peterkallden/llama/blob/master/SECURITY.md)
contains vulnerability reporting and upstream llama.cpp security guidance.
