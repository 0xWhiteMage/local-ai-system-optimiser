# Wave: entry 1597 (2026-12-24)

## 1597. the linux oom killer is structurally late: implemented as the allocator's last resort, it fires only after physical memory and swap are both critically low — by which time thrashing has already destroyed performance — os-augmented oversubscription analysis — https://doi.org/10.1145/3361525.3361534
- Grade: A (peer-reviewed)
- Bucket: memory-management. Why OOM kills never save the workload: the killer fires only after all other reclamation fails, meaning the system has already been thrashing — the performance damage precedes the intervention. File-page thrashing is not mitigated even by removing swap. Reactive killing cannot substitute for proactive pressure management: by the time the OOM killer acts, the latency-sensitive workload has already lost.
