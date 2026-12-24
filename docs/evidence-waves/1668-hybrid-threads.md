# Wave: entry 1668 (2026-12-24)

## 1668. hybrid intel thread advice inverted again: generation throughput kept rising past the fast-core count to peak at 16 threads on a 6p+8e laptop — memory-bound decode measurement — https://manunicholasjacob.com/writing/decode-is-memory-bound/
- Grade: B (single-system measured)
- Bucket: cpu-inference. Direct replication of the anti-pinning finding on hybrid hardware: the common advice to use only P-cores measurably underperforms using all cores for memory-bound decode. When bandwidth is the binding constraint, more memory-parallelism beats per-thread efficiency. E-core inclusion is workload-regime-dependent — consistent with entry 1608's no-universal-placement conclusion.
