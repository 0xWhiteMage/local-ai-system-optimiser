# Wave: entry 1277 (2026-12-24)

## 1277. cgroup cpu weight tail effect: best-effort colocation inflates p99 +30 percent and p99.99 +50 while p50 improves — cgroup idle benchmarking — https://arxiv.org/html/2611.23655
- Grade: B+ (controlled cloudlab measurement with percentile decomposition)
- Bucket: scheduling. The tail-versus-median divergence in CPU sharing: co-locating a best-effort task under cpu.weight improves median latency slightly (core utilization) but inflates P99 by 30% and P99.99 by 50%. Median-based evaluation of CPU-sharing policy is actively misleading — interactive inference quality lives in the tails where sharing costs concentrate.
