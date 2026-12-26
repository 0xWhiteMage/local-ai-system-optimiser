# Wave: entry 6267 (2026-12-26)

## 6267. upstream measurement finds mmap faster than direct io for moe models because sparse expert access faults in only hot experts and page cache enables fast reload making the mmap pathology dense model specific not universal — upstream measurement — https://github.com/ggml-org/llama.cpp/discussions/18758

- Grade: B+ (upstream measurement)
- Bucket: linux-evidence. Mmap verdict nuanced honestly: beneficial for sparse moe access harmful for dense making loading strategy model architecture dependent — memory evidence.
