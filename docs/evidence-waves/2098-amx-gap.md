# Wave: entry 2098 (2026-12-25)

## 2098. intel amx achieves only 5-40 percent of theoretical throughput in llm inference: bursty memory accesses saturate line fill buffers — numa-aware affinity worth 2x — architecture analysis — https://doi.org/10.1109/lca.2026.3693303
- Grade: A- (architecture-level analysis with measurements)
- Bucket: cpu-inference. The cpu-accelerator gap quantified: amx silicon exists but its memory system cannot feed it — the compute-memory gap is structural, and naive scaling triggers synchronization collapse. Matches the decode-latency-floor evidence on cpu: accelerators don't fix memory-system-bound workloads. Also validates strict thread affinity as first-order on multi-socket — cross-socket coherence traffic is the killer.
