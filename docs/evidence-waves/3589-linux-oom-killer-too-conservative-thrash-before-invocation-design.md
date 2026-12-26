# Wave: entry 3589 (2026-12-26)

## 3589. the linux oom killer fires only after physical memory and swap are critically low by design prioritizing progress preservation over performance: the system already thrashes severely before any kill — analysis — https://doi.org/10.1145/3361525.3361534

- Grade: A- (peer-reviewed analysis)
- Bucket: linux-memory. The oom invocation lateness documented as architectural: the killer is a last resort inside the allocator so memory pressure must become catastrophic before relief — throttling happens for hours before the kernel acts. Userspace oom detection exists because the kernel design point is wrong for latency-sensitive operation. Validates psi-based early detection.
