# Wave: entry 3515 (2026-12-26)

## 3515. batched prefill reaches 65.7 percent compute utilization for dense models but only 35.1 percent for moe models under sparsity-adjusted metrics: architecture determines achievable utilization at identical hardware — measurement — https://dr.ntu.edu.sg/bitstreams/3323e286-031f-4170-a5c2-fc59db04adc1/download

- Grade: B+ (controlled measurement)
- Bucket: moe. The moe utilization ceiling quantified: even the most favorable workload lane leaves sparse models at half the dense utilization — the serving tax manifests as unreachable compute. Bandwidth ordering inverts between phases and architectures. Utilization comparisons across model architectures are meaningless without sparsity adjustment.
