# Wave: entry 1334 (2026-12-24)

## 1334. throttled_usec is per-cpu-summed and can exceed wall time; ancestor throttling invisible in cpu.stat — counter semantics documented — https://korur.com/en/insights/cfs-bandwidth-cpu-throttling
- Grade: B+ (kernel-source-verified counter documentation)
- Bucket: cfs-throttle. The throttle-metric traps documented: throttled_usec accumulates per-CPU (8 CPUs throttled 80ms = 640ms of counter), so it is CPU-time-equivalent stall, not wall-clock outage; and parent-cgroup throttling leaves the child's counters at zero — only cpu.stat.local reveals it. Reading throttle state correctly requires both the right file and the right interpretation — corroborating the doctor's CFS-throttle detection design.
