# Getting started

The fastest supported path is a Linux Ninja build with the agent runtime,
Cozo stores and tests enabled. Cozo paths must point at the Cozo C API header
and library on the host.

```bash
cmake -S . -B build-agent-linux -G Ninja \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DLLAMA_BUILD_TESTS=ON \
  -DBUILD_TESTING=ON \
  -DLLAMA_BUILD_SERVER=ON \
  -DLLAMA_MEMORY_COZO=ON \
  -DLLAMA_PLAN_COZO=ON \
  -DLLAMA_AGENT_RUNTIME=ON \
  -DLLAMA_AGENT_TOOLS_CLANG=ON \
  -DCOZO_INCLUDE_DIR="$COZO_INCLUDE_DIR" \
  -DCOZO_LIBRARY="$COZO_LIBRARY"

cmake --build build-agent-linux --parallel 4 \
  --target llama-agent-build-pack
ctest --test-dir build-agent-linux -L agent --output-on-failure
```

To run the daemon, first create a host configuration from the bootstrap
helper, then follow [Daemon usage](../system-overview/daemon.md).

```bash
./scripts/agent-config-bootstrap.sh \
  --model models/model.gguf \
  --embedding-model models/embedding.gguf \
  --cozo-root data \
  --output agent-daemon-config.json
```

For Windows prerequisites and configuration, use the [full build guide](https://github.com/peterkallden/llama/blob/master/docs/agent/agent-build.md).
