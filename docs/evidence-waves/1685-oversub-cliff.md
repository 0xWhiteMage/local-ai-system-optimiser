# Wave: entry 1685 (2026-12-24)

## 1685. unified-memory oversubscription is a cliff not a slope: throughput falls below 1 percent of flat value within 23 percent oversubscription, driven by the os virtual memory subsystem — and the knee sits exactly at the wired limit across two independent frameworks — gpu memory behaviour measurement — https://doi.org/10.5281/zenodo.22741726
- Grade: A- (systematic measurement with cross-framework replication)
- Bucket: apple-silicon. The strongest validation of the macgpu wired-limit design: oversubscribing GPU residency on Apple Silicon collapses throughput 100x+ within a narrow margin, the mechanism is the OS VM subsystem rather than the GPU, and the cliff location is the wired limit — replicated across PyTorch and MLX with independent allocators. Also methodological: zero-filled synthetic benchmarks understate the cost 62x because macOS compresses zero pages. Residency management is THE Apple inference problem.
