# Wave: entry 3089 (2026-12-26)

## 3089. temperature settings alone cause 21 percent inference throughput variance on identical hardware: greedy decoding skips probability branch evaluation — benchmark bias measurement — https://arxiv.org/abs/2605.24217

- Grade: B+ (controlled measurement)
- Bucket: measurement-methodology. The sampling-configuration confound documented: decoding parameters change the arithmetic itself, so benchmarks at temperature zero measure a different workload than production serving — comparisons across papers inherit whichever sampling the authors happened to use. Benchmark reproducibility requires pinning sampling parameters, not just hardware and model. A fifth orthogonal measurement-bias source beyond hardware state.
