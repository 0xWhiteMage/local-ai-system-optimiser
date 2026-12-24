# Wave: entry 1709 (2026-12-24)

## 1709. map_populate thrashing measured: a 96.8gb model on 61gb ram reads 151.8 gib from disk instead of 62.6 gib — the kernel evicts earlier pages mid-populate and re-reads them — llama.cpp measurement — https://github.com/ggml-org/llama.cpp/pull/28055
- Grade: A- (controlled measurement with disk-read counters)
- Bucket: io-loading. Eager population is actively harmful when the model exceeds RAM: wasted IO more than doubles disk reads and nearly doubles load time. The correct policy is size-conditional — populate only when the load fits. Oversized-model loading is a kernel-reclaim interaction, not a disk-speed problem, corroborating the mmap-collapse advisory with the mechanism quantified.
