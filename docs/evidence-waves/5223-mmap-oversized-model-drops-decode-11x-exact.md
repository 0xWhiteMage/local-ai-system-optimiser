# Wave: entry 5223 (2026-12-26)

## 5223. mmap drops decode from 11 to 1 token per second for a 228gb model on a 128gb host because each token faults pages from disk making oversized mmap catastrophic — user measurement — https://github.com/ggml-org/llama.cpp/discussions/24037

- Grade: B (reproducible user measurement, maintainer confirmed)
- Bucket: linux-io. The mmap thrashing extreme: oversized models under mmap decode through page faults making the io method a 10x decode variable — validated replicated.
