# Wave: entry 2563 (2026-12-25)

## 2563. memory high creates livelock protection against memory max: throttled growth prevents reaching the kill threshold — kubernetes kep analysis — https://www.kubernetes.dev/resources/keps/2570/
- Grade: B+ (kubernetes design analysis)
- Bucket: containers. The designed interaction: memory high converts hard oom kills into progressive slowdown — a deliberate availability over latency trade. For inference serving this means degraded tokens per second rather than crashed pods — diagnosis requires knowing the throttle mechanism. The cgroup memory detection in the doctor is validated as the only way to see this state from inside.
