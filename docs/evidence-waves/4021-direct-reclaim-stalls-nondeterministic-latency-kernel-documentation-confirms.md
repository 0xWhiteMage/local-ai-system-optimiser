# Wave: entry 4021 (2026-12-26)

## 4021. direct reclaim and compaction stalls cause significant nondeterministic latency impact confirmed by kernel documentation: memory pressure latency is inherently unpredictable — vendor documentation — https://blogs.oracle.com/linux/anticipating-your-memory-needs

- Grade: A (vendor documentation)
- Bucket: linux-memory. The memory pressure latency nondeterminism confirmed by vendor: once direct reclaim engages allocation latency becomes unbounded and unpredictable making memory pressure a tail-latency catastrophe mechanism — preventing direct reclaim through headroom is the only deterministic defense. Memory headroom is latency determinism. Pressure is chaos.
