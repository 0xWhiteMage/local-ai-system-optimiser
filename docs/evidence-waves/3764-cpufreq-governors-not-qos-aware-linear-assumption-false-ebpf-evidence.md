# Wave: entry 3764 (2026-12-26)

## 3764. linux cpufreq governors assume linear load-frequency relationships that do not hold for latency-critical workloads: kernel-visible utilization is not a proxy for application latency — measurement — https://dl.acm.org/doi/full/10.1145/3797905.3800518

- Grade: B+ (peer-reviewed measurement)
- Bucket: cpugov. Direct evidence on the experimental cpugov tier: the default governor's core assumption is structurally wrong for latency-critical inference because utilization does not predict required frequency — ebpf qos-aware governors exist in research but nothing shippable is universal. Strengthens the case for keeping cpugov experimental: the correct answer is workload-specific feedback not any static governor. Experimental placement confirmed correct.
