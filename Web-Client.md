# Web client

The example application is a Vue 3/TypeScript workspace for talking to llama-agent,
inspecting its work and reopening saved resources. It combines conversation, data,
documents and specialized apps. The daemon owns sessions, execution, policy and storage;
the browser owns presentation and local drafts.

## Views and functions

| View | What a user can do | Requirements and limits |
| --- | --- | --- |
| Chat and projects | Create projects/chats, reopen conversations, load older messages, send or queue questions and cancel the active turn. | Transcripts come from persisted daemon context; missing history is reported rather than reconstructed from summaries. |
| Resources | Browse scoped chat/project files and datasets, preview sources, select chat references and open workspaces or saved cases. | Each read is independently authorized. Browsing does not start analysis. |
| Data Explorer | Inspect metadata/schema and bounded sample rows from one dataset, resource or repository-relative path; sort columns or show structured JSON. | Read-only host calls without generation. Sorting applies to displayed rows, not the full dataset. |
| Workflow Inspector | Follow plan/step progress and tool outcomes from structured runtime events. | An event view, not a plan editor or guarantee of complete retained history. |
| Project graph browser | Find nodes, filter incoming/outgoing relations, expand neighborhoods and inspect permitted source context. | Requires a project and authorized graph reads; proposals retain unverified status. |
| Document editor | Create, upload/import, open, edit, save and download documents; discuss selected content or request review. | Requires the built first-party app and document authority. Revisions and browser drafts remain separate. |
| Investigation Workspace | Select document/log/search sources, inspect case evidence, launch methods, review actor associations and reopen frozen reports. | Requires investigation storage/configuration, source access and the app/tools. |
| Analysis starting points | Begin with a question, hypothesis, existing material, actor/event investigation or previous work. | Questions/hypotheses submit ordinary chat without implicitly requiring or attaching a case. |
| Report and graph views | Inspect saved report cards, citations, frozen tool observations, figures and research/code graphs. | Saved snapshots and transient graphs have different lifetimes and evidence meanings. |
| Status floater | Inspect connection/authentication, readiness, stores/providers, metrics, capabilities, tool descriptions, app launchers and events. | Host-reported status; not an editor for model or policy configuration. |

Applications occupy the main workspace with chat alongside. The document editor remains
mounted during chat updates, preserving its draft/selection. Below 1,000 pixels the panes
stack. Leaving a document follows its protected save/discard/cancel or report-review flow.

## Typical use

1. Connect to the adapter and provide a bearer token if required. Check readiness and
   the exposed tool profile in the floater.
2. Select a project/chat, upload a file or select existing references, then ask a question.
3. Inspect sources directly in Data Explorer, follow execution in Workflow Inspector,
   or open an available specialized app.
4. Reopen a saved report and its references, import an attachment through its edit action,
   or create a document. Save, discuss the selected revision or request review.

Save makes no model call. Review uses an ordinary agent turn; model patch proposals require
explicit acceptance. Changed prose does not inherit factual support from retained citations.
See [Documents, reports and visualizations](Documents-Reports-and-Visualizations) for the
revision and evidence contracts, and [Investigation workspace](Investigation-Workspace)
for case methods and analyst review.

Audio recording uses browser microphone permission and `MediaRecorder`, then uploads a
binary resource for the next turn. Transcription requires host processors/model support;
the browser does not recognize speech itself. The documented resource upload ceiling is
1 MiB for text or binary; downloads have a separate adapter limit.

Queued questions/reviews retain their originating session and context. Failed entries can
be retried. Reload leaves uncertain in-flight entries for review rather than automatically
replaying them. Reconnect refreshes authoritative chat history without resubmitting work.
Accepted turns remain daemon-owned when switching chats. SSE has no general replay guarantee.

## Saved output, paused review and continuation

Report cards now show review progress and exact reviewed excerpts independently from
storage/coverage. **Ej godkänt utkast** permanently identifies an unapproved draft, including
after reload. Budget-paused review can offer **Continue remaining work**, starting a new
user turn with prior-plan context and current permissions. It does not automatically attach
the currently open case or replay completed mutations. A validated blocked outcome instead
shows its reason with `paused: false`; it is not accepted output or an infrastructure error.

Terminal failure events do not discard a pending HTTP result carrying draft/review data;
cancellation still cancels. Display-only draft/review records stay outside accepted model
history. See [Synthesis and review](Synthesis-and-Review) and
[Continuation and checkpoints](Continuation-and-Checkpoints).

## Architecture and authority

```mermaid
flowchart LR
    B[Browser workspace and local drafts] -->|HTTP API| W[llama-agent-web adapter]
    W -->|JSONL over TCP| D[llama-agent-daemon]
    D --> R[Runtime, tools and scoped stores]
    D -->|Daemon events| W
    W -->|SSE| B
    B --> A[Sandboxed MCP App]
    A -->|Scoped host bridge| B
```

The frontend is static files. A separate C++ `llama-agent-web` process adapts HTTP/SSE to
daemon JSONL/TCP. A reverse proxy can serve the files and forward `/api`. SSE uses `fetch`
to carry an Authorization header. Session/turn identities and request generations reject
late responses belonging to an earlier view.

Projects/chats use `/api/v1/projects` and `/api/v1/chats`; resources use
`/api/v1/resources`, turns `/api/v1/turns`, status `/api/v1/status` and events
`/api/v1/events`. Direct read-only inspection uses `/api/v1/tools/call`; MCP Apps use
their own resource/call bridge. See [HTTP/SSE API](HTTP-SSE-API) and the source README.

Navigation metadata is stored through daemon resources in the configured `web` namespace.
It is not a per-user directory/ACL system or production login solution. Selecting a project
never grants resource authority. Sandboxed apps receive no daemon token, and visibility or
read-only hints cannot grant access. First-party editor and analyst-review writes use
their specific host bindings; see [MCP](MCP).

## Build and run quick guide

From the source repository root, using your configured build directory:

```sh
cmake --build build-agent --target llama-agent-web
cd examples/llama-agent.web
npm ci
npm run dev
```

Start the daemon's JSONL/TCP listener and the web adapter using the
[deployment instructions](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/docs/agent/agent-daemon-usage.md).
Vite defaults to `http://127.0.0.1:5173` and proxies `/api` to port 8090.
`VITE_AGENT_DEV_PROXY` changes the adapter target. For static deployment,
`npm run build` creates `dist/`; the README includes a loopback Nginx example with
SSE buffering disabled. Network exposure needs deployment-specific authentication/TLS.

First-party apps have separate bundle commands, including `npm run build:document-editor`
and `npm run build:investigation-workspace`. Build required bundles and their consuming
C++ targets for the deployment. Available views follow advertised host capabilities;
opening a view cannot enable Cozo, install a processor or grant an omitted tool.

Open the full workspace root URL, then **Connected -> Applications** for Analysis and
other apps; opening an embedded HTML file directly supplies no daemon services. Case
creation requires one authorized initial resource or configured search source. An
uploaded first source does not automatically start analysis.

If Analysis reports unavailable storage, inspect persistent `stores.data` and resource
blob/metadata configuration, not just the Connected indicator. Wait for bootstrap/import
readiness, restart after host config changes and reload the app. The web adapter's daemon
authorization must match TCP caller policy, and the Vite target must match the adapter port.

The source README retains a deferred verification handoff for the workspace redesign.
This page describes source implementation; this documentation review runs no browser or
model smoke and does not establish every interaction as verified.

## Source and related pages

- [Web README](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/examples/llama-agent.web/README.md) — setup, API routes and limits.
- [Workspace composition](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/examples/llama-agent.web/src/App.vue), [session/queues](https://github.com/peterkallden/llama/blob/kallden/agent-model-adaptation/examples/llama-agent.web/src/session.ts), [view components](https://github.com/peterkallden/llama/tree/kallden/agent-model-adaptation/examples/llama-agent.web/src/components).
- [Project context graph](Project-Context-Graph), [Source code analysis](Source-Code-Analysis), [Deployment](Deployment), [Verification and limitations](Verification-and-Limitations).
