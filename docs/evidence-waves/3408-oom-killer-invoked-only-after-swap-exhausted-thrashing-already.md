# Wave: entry 3408 (2026-12-26)

## 3408. the linux oom killer is invoked only when swap is almost used up at which point the system has already suffered significant memory thrashing: the last resort arrives after the damage — analysis — https://doi.org/10.1145/3361525.3361534

- Grade: A- (peer-reviewed analysis)
- Bucket: linux-memory. The oom timing paradox documented: the killer prioritizes saving execution progress over performance — it cannot prevent thrashing because it fires after thrashing is established. Even file-page thrashing precedes invocation. Memory protection must act at pressure onset not exhaustion — exactly what psi-based early detection enables.
