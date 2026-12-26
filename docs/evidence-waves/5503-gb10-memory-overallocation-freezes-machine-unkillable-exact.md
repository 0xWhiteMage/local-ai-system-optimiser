# Wave: entry 5503 (2026-12-26)

## 5503. gb10 device memory overcommit freezes the entire machine with processes unkillable even by sigkill because the driver retries instead of failing and allocations are invisible to cgroups requiring hard power off — reproducible bug report — https://forums.developer.nvidia.com/t/poor-memory-handling-on-gb10-with-unified-memory/390055

- Grade: B+ (reproducible bug report)
- Bucket: gb10. oom-evidence. CRITICAL the gb10 memory freeze: overcommitting unified memory is a machine killing event not a clean error making memory headroom a stability requirement — reproduced. amd strix halo fails cleanly in contrast.
