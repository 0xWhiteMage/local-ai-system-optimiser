# Wave: entry 5224 (2026-12-26)

## 5224. llama cpp auto load mode enables mmap for many cpu and vulkan setups by default making the regression opt-out not opt-in — upstream documentation — https://github.com/ggml-org/llama.cpp/discussions/24037

- Grade: B+ (upstream documented)
- Bucket: linux-io. The default trap: mmap is the default behavior making its pathologies the default experience for large models — documented.
