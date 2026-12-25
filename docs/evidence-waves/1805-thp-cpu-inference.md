# Wave: entry 1805 (2026-12-25)

## 1805. thp settings measured head-to-head on cpu inference with rotation and cache dropping: hugepages give 10x fewer tlb misses but only about 2.5 percent more tokens — desai vllm-cpu measurement — https://ardecode.github.io/llm/inference/benchmarking/2026/11/14/hugepages-cpu-inference/
- Grade: A- (controlled measurement, rotation-controlled drift)
- Bucket: memory-management. The TLB-miss reduction is real but the throughput translation is small — 10x fewer misses buying 2.5% throughput means TLB misses were never the bottleneck at this configuration. Precision on the hugepage value proposition: the benefit is proportional to how much time the workload actually spends in page faults and walks, which is phase- and allocation-pattern-dependent. madvise-directed captures most of it without the bloat risk.
