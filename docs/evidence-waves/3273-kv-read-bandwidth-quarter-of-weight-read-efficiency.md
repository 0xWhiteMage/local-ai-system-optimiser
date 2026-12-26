# Wave: entry 3273 (2026-12-26)

## 3273. on gb10 decode, vllm extracts 87 percent of achievable bandwidth reading weights but only 26-28 percent reading kv cache: access efficiency is data-structure-dependent — measurement — https://sampooni.github.io/kv-cache-docs/appendix/l-measurements.html

- Grade: B+ (controlled measurement)
- Bucket: gb10-hardware. The kv-bandwidth inefficiency measured on target hardware: scattered kv access achieves a quarter the bandwidth of contiguous weight streaming — long-context decode loses bandwidth to access pattern, not hardware. Explains why kv-heavy workloads underperform bandwidth arithmetic: effective bandwidth is access-pattern-shaped. Memory layout of the cache is a first-order decode variable.
