# Wave: entry 3428 (2026-12-26)

## 3428. for decode-dominant workloads single-gpu execution is optimal for both latency and throughput because communication outweighs parallelism while tensor parallelism boosts prefill-dominant throughput 36.6 percent — measurement — https://arxiv.org/abs/2512.01644

- Grade: A- (peer-reviewed measurement)
- Bucket: tensor-parallelism. The phase-dependent parallelization law quantified: the same gpus and model flip optimal configuration with workload shape — decode pays synchronization it cannot amortize while prefill parallelizes cleanly. Operators must match parallelism to traffic not hardware. Distribution decisions are workload decisions.
