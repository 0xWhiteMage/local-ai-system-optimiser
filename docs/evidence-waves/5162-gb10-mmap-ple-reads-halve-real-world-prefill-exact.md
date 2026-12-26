# Wave: entry 5162 (2026-12-26)

## 5162. mmap backed ple reads drop real world prefill from 700 to 300 tokens per second on gb10 because mmap over-reads kilobytes for every hundred useful bytes — maintainer measurement — https://github.com/ggml-org/llama.cpp/pull/28136

- Grade: B+ (maintainer measurement on target hardware)
- Bucket: gb10. The mmap pathology replicated again: mmap incurs read amplification on small scattered accesses making direct io faster for real workloads on gb10 — validated. synthetic benchmarks with repeated tokens hide the cost.
