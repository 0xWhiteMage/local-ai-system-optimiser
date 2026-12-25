# Wave: entry 1807 (2026-12-25)

## 1807. llama.cpp upstream pr requests hugepages for server cache state with LLAMA_SERVER_CACHE_HUGEPAGE opt-in — engine-level adoption of the madvise-directed pattern — upstream evidence — https://github.com/ggml-org/llama.cpp/pull/32758
- Grade: B+ (upstream engineering evidence)
- Bucket: memory-management. The ecosystem converging on the correct split: engines opt into hugepages for their large snapshot allocations via madvise rather than systems forcing always globally. Validates the project's posture — engine-directed madvise is where the wins live, system-wide always carries the bloat and latency regressions measured elsewhere.
