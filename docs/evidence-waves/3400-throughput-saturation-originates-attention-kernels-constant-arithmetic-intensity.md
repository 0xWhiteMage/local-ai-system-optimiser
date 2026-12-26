# Wave: entry 3400 (2026-12-26)

## 3400. decode throughput saturation originates in attention kernels whose arithmetic intensity stays nearly constant as context grows driving dram saturation while compute remains far below limit — hardware-profiled measurement — https://arxiv.org/abs/2607.29575

- Grade: A- (peer-reviewed measurement)
- Bucket: decode-physics. The batching-plateau mechanism nailed with hardware counters: attention not mlp is the saturation source — growing context pins intensity while batch cannot raise it. Up to 55gb of gpu memory allocation avoidable at minimal throughput loss once the knee is located. Explains why bigger batches stop helping before memory runs out.
