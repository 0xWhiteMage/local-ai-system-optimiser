# Wave: entry 2297 (2026-12-25)

## 2297. thread pinning eliminates the 50-percent-load latency spike: spurious migrations stack multiple threads on single cores — 20-line fix — eurosys measurement — https://csl.stanford.edu/~christos/publications/2014.mutilate.eurosys.pdf
- Grade: A (peer-reviewed)
- Bucket: kernel-config. The migration pathology quantified at source: n threads on n cores sounds ideal but the scheduler's migrations create stacking — pinning eliminates the spike entirely. The load-balancing machinery itself causes the pathology it aims to prevent at high utilization. Thread pinning evidence is positive here for dedicated latency-critical processes — but requires application-level implementation, matching the project's posture (engine-owned, not os-forced).
