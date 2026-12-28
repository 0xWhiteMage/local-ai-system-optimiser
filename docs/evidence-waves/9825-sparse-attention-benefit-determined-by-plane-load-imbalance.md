# Wave: entry 9825 (2026-12-26)

## 9825. HBF serving measurement with plane-load statistics from real requests: sparse-attention throughput benefits in batched decode serving are determined by plane-load imbalance across the flash array — a workload-dependent substrate property invisible to algorithm-level analysis — with cluster-based configuration improving long-context throughput 3.33x for Llama-3.1-405B and 2.61x for Llama-4-Maverick under a 100ms TPOT SLO, across both 1us and 4us page-read latencies. Sparse attention is not a compute optimization but a traffic-shape optimization: its value depends on how the memory substrate parallelizes the surviving reads, so the same sparsity pattern is worth different multiples on different substrates. Algorithm-level speedup claims without substrate-load modelling are meaningless for flash-backed serving. Real-request statistics, not synthetic uniform load, must drive configuration. https://arxiv.org/abs/2612.38637

- Grade: A-
- Bucket: memory-hierarchy
