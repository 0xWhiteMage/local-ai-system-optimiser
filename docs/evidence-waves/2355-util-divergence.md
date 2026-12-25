# Wave: entry 2355 (2026-12-25)

## 2355. gpu utilization and sm utilization diverge systematically: high gpu util with low sm util identifies under-parallelized applications — production measurement — https://dl.acm.org/doi/10.1145/3784828.3785156
- Grade: A- (production measurement)
- Bucket: methodology. The diagnostic use of metric divergence: comparing the two utilization metrics identifies applications not launching enough parallelism — decode inference exactly fits this profile. Small-batch decode reads high gpu-util while using a fraction of compute — the metrics confirm the padded-tile/decode-underutilization findings from operational data.
