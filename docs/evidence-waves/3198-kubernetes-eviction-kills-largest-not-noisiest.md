# Wave: entry 3198 (2026-12-26)

## 3198. kubernetes node-pressure eviction terminates the most memory-intensive workload regardless of fault: a small noisy neighbor can cause eviction of the critical large workload — mechanism documentation — https://dl.acm.org/doi/pdf/10.1145/3801619.3801680

- Grade: A- (peer-reviewed analysis)
- Bucket: linux-memory. The eviction inversion documented: memory-pressure response selects victims by size not culpability — the workload that caused the pressure survives while the innocent large workload dies. Inference serving is structurally the eviction victim: largest memory consumer on any shared node. Validates dedicated-node placement guidance for inference workloads.
