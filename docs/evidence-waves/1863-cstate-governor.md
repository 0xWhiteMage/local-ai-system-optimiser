# Wave: entry 1863 (2026-12-25)

## 1863. c-state response time nearly halves with load-aware management versus default: the default governor mismanages shallow versus deep states at low load — carb measurement — https://skanev.org/papers/cal16carb.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: cpu-power. Even the default c-state governor is measurably wrong for latency-sensitive workloads: response times nearly 2x worse than load-aware management at low load, because the default cannot see request rate when picking state depth. The os power management layer lacks the workload signal — another instance of the measurement-infrastructure gap: the kernel has the lever but not the information to use it correctly.
