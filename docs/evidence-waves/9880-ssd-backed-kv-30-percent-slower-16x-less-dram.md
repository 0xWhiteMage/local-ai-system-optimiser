# Wave: entry 9880 (2026-12-26)

## 9880. HyMCache measurement on a real CXL-hybrid-memory prototype: multi-turn KV-cache access is read-dominant, predictable, and append-only — exploitable structure — enabling DRAM-scale KV-cache efficiency at SSD-level cost, outperforming local LMCache by 3.0x in single-node serving under the same DRAM budget and coming within about 30% of 1TB distributed-DRAM Mooncake performance while using 16x less DRAM. The KV-reuse working set does not need DRAM uniformly: access-pattern structure determines what the memory tier must guarantee, and the slow tier carries capacity while the fast tier carries only the latency-critical staging. Memory-tier cost-performance is a workload-structure property: the same media hierarchy is worth 3x or nothing depending on whether the access pattern is exploitable. TB-scale shared context is affordable when the memory design follows the access pattern instead of the peak-rate spec sheet. https://arxiv.org/abs/2607.18141

- Grade: A-
- Bucket: memory-hierarchy
