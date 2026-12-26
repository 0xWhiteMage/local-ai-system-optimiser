# Wave: entry 3066 (2026-12-26)

## 3066. unconstrained inference threading is slower than pinned threading: oversubscribed threads spill onto e-cores and degrade latency below the 4-8 thread sweet spot — controlled measurement — https://www.atlantis-press.com/article/126028687.pdf

- Grade: B+ (controlled measurement)
- Bucket: cpu-inference. The thread-count inversion measured on heterogeneous cores: more threads hurt once the scheduler spills work onto weak cores — the optimum is set by strong-core count, not logical-core count. Replicates the heterogeneous-topology findings: default thread-count heuristics assume homogeneous cores. Thread count is a topology-dependent tuning decision, not a more-is-better dial.
