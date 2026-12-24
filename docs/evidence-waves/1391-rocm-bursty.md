# Wave: entry 1391 (2026-12-24)

## 1391. rocm bursty gpu utilization during token generation: generation-phase utilization instability marks backend inefficiency — upstream issue measurements — https://github.com/ggml-org/llama.cpp/issues/20934
- Grade: B (upstream engineering measurements across driver versions)
- Bucket: amd-backends. ROCm decode inefficiency symptom documented: bursty GPU utilization during token generation versus Vulkan's stable throughput — decode should be a smooth memory-streaming phase, so utilization oscillation indicates launch/sync overhead between kernels. Backend quality shows in utilization smoothness, not just mean throughput.
