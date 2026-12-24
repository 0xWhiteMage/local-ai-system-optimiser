# Wave: entry 1563 (2026-12-24)

## 1563. smt effect is application-sensitive: single-thread pinning yields 2x qps for scalable latency-critical applications while others are entirely insensitive — cloud application measurement — https://doi.org/10.1016/j.future.2022.01.025
- Grade: A (peer-reviewed systematic analysis)
- Bucket: cpu-topology. Hyperthreading is not universally good or bad: latency-critical scalable applications lose up to half their throughput when threads share physical cores (2x QPS advantage for separate-core pinning) — while insensitive applications show no difference because CPU isn't their critical resource. SMT configuration is a per-workload decision: universal enable-or-disable advice fails both directions.
