# Wave: entry 1278 (2026-12-24)

## 1278. ebpf scheduler instrumentation detects noisy neighbors inside cpu-isolated cgroups — in-kernel profiling study — https://doi.org/10.1145/3676151.3719376
- Grade: A- (peer-reviewed, in-kernel scheduling latency and preemption measurement)
- Bucket: observability. Scheduling latency and preemption frequency captured via eBPF identify noisy neighbors even in cpu-isolated cgroup configurations — isolation does not eliminate interference, it just moves it below the scheduler surface where only in-kernel instrumentation can see it.
