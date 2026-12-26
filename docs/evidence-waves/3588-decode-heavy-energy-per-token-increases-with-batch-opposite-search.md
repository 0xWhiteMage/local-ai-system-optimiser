# Wave: entry 3588 (2026-12-26)

## 3588. energy per token increases monotonically with batch size for decode-heavy chain workloads while llm-powered search shows the opposite pattern: batching energy benefit is workload-shape-dependent not universal — measurement — https://dl.acm.org/doi/10.1145/3788089

- Grade: A- (peer-reviewed measurement)
- Bucket: energy. The batching-energy inversion documented: decode-dominated work pays energy for padding and synchronization as batch grows while prefill-dominated work amortizes — the energy-optimal batch size is a workload property. Throughput-optimal and energy-optimal points diverge. Batch sizing cannot be one-size-fits-all for energy.
