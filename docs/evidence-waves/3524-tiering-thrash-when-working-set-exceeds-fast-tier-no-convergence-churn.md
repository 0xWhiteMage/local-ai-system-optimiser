# Wave: entry 3524 (2026-12-26)

## 3524. when working set exceeds fast-tier capacity page promotion rates stay persistently high with no convergence: tiered memory chases its tail migrating more data than dram can hold — measurement — https://doi.org/10.1145/3748522.3779819

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The tiering capacity cliff documented: tiering converges only when the hot set fits — beyond capacity the migration machinery itself becomes the workload consuming bandwidth in permanent oscillation. Even nominal fit thrashes because kernel reservations shrink usable capacity below the tier size. Tiering margins must account for kernel overhead.
