# Wave: entry 1710 (2026-12-24)

## 1710. direct io model loading on dgx spark: gpt-oss-120b mmap load 110s first and 67s cached versus consistent 10.5s uncached — llama.cpp pr on target hardware — https://github.com/ggml-org/llama.cpp/pull/18012
- Grade: A- (controlled measurement on target hardware)
- Bucket: io-loading. The page cache is a liability for single-pass model loading on GB10: bypassing it makes load time consistent at sequential disk speed, 6-10x faster than cold mmap. But the tradeoff inverts for repeated loads and MoE partial residency — mmap keeps the model cached for instant reload and lets unused experts stay unread. Loading strategy is workload-shaped: one-shot versus repeated versus expert-sparse. Engine-level, not OS-level, but OS page-cache behaviour is what creates the spread.
