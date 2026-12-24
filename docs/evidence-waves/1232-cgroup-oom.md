# Wave: entry 1232 (2026-12-24)

## 1232. cgroup oom fires inside memory.max regardless of free host memory; the global killer is a different path — kernel internals — https://kernel-internals.org/mm/memcg-oom/
- Grade: A- (kernel-mechanism reference documentation)
- Bucket: oom. The two OOM paths are independent: cgroup OOM fires when a cgroup exceeds memory.max after internal reclaim — even with gigabytes free system-wide — while the global killer only fires on system-wide exhaustion. Container memory limits create kill domains invisible to host-level monitoring: memory headroom outside the container provides zero protection inside it.
