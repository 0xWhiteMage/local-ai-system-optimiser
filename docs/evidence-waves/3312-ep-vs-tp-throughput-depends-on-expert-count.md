# Wave: entry 3312 (2026-12-26)

## 3312. expert parallelism achieves 85-102 percent of tensor parallelism throughput depending on expert count matching or exceeding tp at 60-64 experts while naive hybrid placement underperforms both — measurement — https://doi.org/10.1109/sieds69358.2026.11540265

- Grade: B+ (peer-reviewed measurement)
- Bucket: parallelism. The ep-tp crossover quantified: the right parallelism strategy is architecture-determined not universal — expert count decides which axis wins. Naive combinations are worse than either pure strategy. Deployment configuration is a per-model decision again — no universal parallelism answer exists.
