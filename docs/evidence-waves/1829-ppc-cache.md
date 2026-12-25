# Wave: entry 1829 (2026-12-25)

## 1829. programmable page cache for model loading: fadvise dontneed marks clean pages reclaimable in read-only scenarios while prefetch exploits idle io — kernel policy customization without engine modification — ppc fast measurement — https://www.usenix.org/system/files/fast26-liu-yubo.pdf
- Grade: A (peer-reviewed systems measurement)
- Bucket: io-storage. The page cache policy itself is a tunable layer for model loading: read-only model files can be preemptively evicted safely and prefetched deliberately. Kernel-managed tiering approaches are converging from multiple groups — the os memory layer is becoming inference-aware in the literature. Watch item for future integration surface: fadvise hints are engine-invokable, eviction thresholds are os-level.
