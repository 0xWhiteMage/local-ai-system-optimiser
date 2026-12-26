# Wave: entry 5249 (2026-12-26)

## 5249. vulkan moe decode on rdna4 achieves only 25 percent of bandwidth roofline despite 92 percent gpu occupancy because expert dispatch is hundreds of tiny latency bound kernels — upstream measurement — https://github.com/ggml-org/llama.cpp/issues/33270

- Grade: B+ (upstream measurement, mechanism identified)
- Bucket: amd. The moe dispatch overhead: expert parallelism fragments decode into small kernels making moe memory bound in theory but latency bound in practice — mechanism validated.
