# Wave: entry 2032 (2026-12-25)

## 2032. static cgroup limits cause 20-40x p95 latency degradation for resident llm inference: psi-gated admission recovers 6.8x — controlled measurement — https://adgonzalez2018.github.io/papers/OS_LLM.pdf
- Grade: A- (controlled measurement)
- Bucket: containers. The strongest direct evidence yet for the project's cgroup detection: static cpu/memory limits designed for traditional workloads are fundamentally mismatched to bursty inference — p95 explodes 20-40x under concurrency. The recovery path is pressure-aware admission (psi), validating the kernel's psi interface as the correct signal. Container-deployed inference with default resource limits is silently catastrophic at the tail.
