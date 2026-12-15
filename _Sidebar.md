## llama-agent

- [Home](HOME)

### Main areas

- [Development](Development)
- [System Overview](System-Overview)
- [Security](Security)
- [Roadmap](Roadmap)

### System Overview

- [Concepts](Concepts)
- [Architecture](Architecture)
- [Model Roles and Topology](Model-Roles-and-Topology)
- [Model Profiles and Catalog](Model-Profiles-and-Catalog)
  - [HTTP Inference](HTTP-Inference)
- [Runtime State and Model Lifetimes](Runtime-State-and-Model-Lifetimes)
- [Principles](Principles)

#### Runtime and execution

- [Runtime](Runtime)
- [Runtime Phases and Drivers](Runtime-Phases-and-Drivers)
- [Sessions and Turns](Sessions-and-Turns)
- [Thinking Modes](Thinking-Modes)
- [Planning](Planning)
  - [Workflow Orchestration](Workflow-Orchestration)
- [Inference and Scheduling](Inference-and-Scheduling)
- [Context Budgets and Compaction](Context-Budgets-and-Compaction)
- [Continuation and Checkpoints](Continuation-and-Checkpoints)
- [Structured Generation and Repair](Structured-Generation-and-Repair)
- [Host Verification and Repair](Host-Verification-and-Repair)
- [Synthesis and Review](Synthesis-and-Review)
- [Failure Model and Recovery](Failure-Model-and-Recovery)

#### Tools and state

- [Tools and Capabilities](Tools-and-Capabilities)
  - [Tool Reference](Tool-Reference)
- [Configuration and Capabilities](Configuration-and-Capabilities)
- [Resources and Artifacts](Resources-and-Artifacts)
- [Chunking and Resource Processing](Chunking-and-Resource-Processing)
- [Persistence](Persistence)
- [Storage Backends and Capabilities](Storage-Backends-and-Capabilities)
- [Schema Evolution and Migrations](Schema-Evolution-and-Migrations)
- [State Ownership and Lifetimes](State-Ownership-and-Lifetimes)
- [Research and Evidence](Research-and-Evidence)
- [Project Context Graph](Project-Context-Graph)
- [Investigation Workspace](Investigation-Workspace)
- [Documents, Reports and Visualizations](Documents-Reports-and-Visualizations)
- [Learning and Behavioral Reuse](Learning-and-Behavioral-Reuse)
- [Model Adaptation](Model-Adaptation)
  - [SemiOracle](SemiOracle)
  - [Historical Outcome Guidance](Outcome-Guidance)
  - [Training Model Adapters](Training-Model-Adapters)
  - [FlyDelta Sideband Learning](FlyDelta-Sideband-Learning)
    - [Architectural Model](FlyDelta-Architectural-Model)
    - [Algorithms](FlyDelta-Algorithms)
    - [Concepts and Synthesis](FlyDelta-Concepts-and-Synthesis)
    - [Reuse and Canary](FlyDelta-Reuse-and-Canary)
    - [Configuration](FlyDelta-Configuration)
    - [Dose and Experiments](FlyDelta-Dose-and-Experiments)
- [Agent Packages and Bootstrap](Agent-Packages-and-Bootstrap)

#### Integration surfaces

- [Daemon and Protocols](Daemon-and-Protocols)
- [Configuration Lifecycle and Reload](Configuration-Lifecycle-and-Reload)
- [Protocols and Events](Protocols-and-Events)
- [JSONL Protocol and Daemon API](JSONL-Protocol-and-Daemon-API)
- [Request Delivery and Retries](Request-Delivery-and-Retries)
- [Event Delivery and Backpressure](Event-Delivery-and-Backpressure)
- [HTTP/SSE API](HTTP-SSE-API)
- [MCP](MCP)
- [OpenAPI Providers](OpenAPI-Providers)
- [Multimodal](Multimodal)
- [Platforms and Clients](Platforms-and-Clients)
  - [Web Client](Web-Client)
  - [Android Integration](Android-Integration)
- [Sandbox and Execution](Sandbox-and-Execution)

#### Architecture reference

- [Design Decisions and Constraints](Design-Decisions-and-Constraints)

#### Model and tool boundary

- [Compact Contracts and Model Projections](Compact-Contracts-and-Model-Projections)
  - [Model-facing DSL](Model-Facing-DSL)
- [Tool Catalog and Navigation](Tool-Catalog-and-Navigation)
- [Typed Bindings and Observations](Typed-Bindings-and-Observations)

### Development

- [Getting Started](Getting-Started)
- [Build and Test](Build-and-Test)
- [Repository Structure](Repository-Structure)
- [Library Architecture](Library-Architecture)

#### Developer workflow

- [Development Environment](Development-Environment)
- [Development Methods](Development-Methods)
- [Source Code Analysis](Source-Code-Analysis)
- [Adding a Tool](Adding-a-Tool)
- [Extending the Agent](Extending)
- [Debugging](Debugging)
- [CI and Packaging](CI-and-Packaging)

### Deployment

- [Deployment](Deployment)
- [Operating and Configuring llama-agent](Operating-and-Configuring-llama-agent)
- [Provider Quick Guide](Provider-Quick-Guide)
- [Tuning and Troubleshooting](Tuning-and-Troubleshooting)

### Security

- [Security Model](Security-Model)

#### Authority and trust

- [Trust Boundaries](Trust-Boundaries)
- [Tool Authority](Tool-Authority)
- [Credentials and Secrets](Credentials-and-Secrets)

#### Data and integrations

- [Resource Security](Resource-Security)
- [MCP Security](MCP-Security)
- [Persistence and Data Protection](Persistence-and-Data-Protection)
- [Network Security](Network-Security)

#### Runtime operations

- [Sandbox and Deployment](Sandbox-and-Deployment)
- [Logging and Tracing](Logging-and-Tracing)
- [Threat Model](Threat-Model)
- [Verification and Limitations](Verification-and-Limitations)

### Roadmap

- [Current State](Current-State)
- [Near Term](Near-Term)

### Experimental research

- [Tokenwise Recirculation](Tokenwise-Recirculation)
- [Vulkan research](Vulkan-Research)
  - [ASTC-backed Vulkan weights](ASTC-Vulkan)
    - [Current recommended research path](ASTC-Vulkan-Current-Path)
    - [Representations and algorithms](ASTC-Vulkan-Representations-and-Algorithms)
    - [Offline algorithms and evaluation](ASTC-Vulkan-Offline-Algorithms-and-Evaluation)
    - [Encoding and GPU oracles](ASTC-Vulkan-Encoding-and-GPU-Oracles)
    - [GPU encoder and compute algorithms](ASTC-Vulkan-GPU-Algorithms)
    - [Cache artifacts and ASTCCM](ASTC-Vulkan-Cache-Artifacts-and-ASTCCM)
    - [Runtime integration, residency and fallback](ASTC-Vulkan-Runtime-Integration)
    - [Quality evidence and diagnostic history](ASTC-Vulkan-Quality-Evidence)
    - [Reproducibility and benchmarks](ASTC-Vulkan-Reproducibility-and-Benchmarks)
