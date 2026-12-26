# Wave: entry 3889 (2026-12-26)

## 3889. memory locking strategies span orders of magnitude: map_locked costs 9.5 seconds upfront, per-page mlock costs 722ms in processing, lock-on-fault costs 42ms — the pinning mechanism determines where the cost lands — measurement — https://lore.landau.one/lkml/20150513150036.GG1227@akamai.com/1-a.txt

- Grade: B+ (kernel developer measurement)
- Bucket: linux-memory. The memory-pinning cost decomposition: pinning is never free — the cost is either upfront population or per-access fault handling. For inference model loading this means pinned weights trade startup time for runtime consistency. Memory pinning is a cost-shifting mechanism not a cost-eliminating one.
