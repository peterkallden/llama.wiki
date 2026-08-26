# Development Environment

| Capability | Typical dependency | Required? |
| --- | --- | --- |
| C/C++ build | CMake, Ninja, GCC/Clang or MSVC | Yes |
| Agent stores | Cozo C API, or optional SQLite profile | Profile-dependent |
| Semantic tooling | clang and clangd | Optional |
| Android | Android Studio, SDK, NDK and emulator | Android work only |
| GPU backends | CUDA or Vulkan SDK | Backend-dependent |
| Resource processors | Pandoc, Tesseract, MuPDF, Ghostscript | Processor-dependent |
| Diagnostics | GDB and sanitizers | Debugging/CI-dependent |
| Sandboxes | Docker/Podman, Kubernetes or LXC | Backend-dependent |

Keep these dependencies outside the common runtime contracts. A build may omit
an optional provider, but a configured required backend must be available or
startup should report an explicit failure.
