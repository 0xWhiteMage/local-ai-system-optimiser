# Wave: entry 1783 (2026-12-25)

## 1783. dirty memory cache value is storage-speed-dependent: fast ssds gain little from large write caches because io reduction techniques lose value — pgbent postgresql measurement — https://getbent.io/platform/linux-dirty-memory/
- Grade: B+ (controlled measurement)
- Bucket: io-storage. The correct write-cache size depends on the storage beneath it: slow storage benefits from big dirty caches (combining, sorting, rewrite reduction), fast NVMe does not. Same knob, opposite advice depending on hardware — the no-universal-configuration pattern in storage. Dirty memory tuning is a latency-versus-throughput placement decision, not a free win either direction.
