# Wave: entry 2682 (2026-12-26)

## 2682. zswap versus zram measured under pressure: zram lz4 fastest but its memory is not charged to the cgroup that caused it — zswap pool is charged — debian cloud kernel lacks zswap entirely — controlled measurement — https://www.bigiron.cc/guides/zswap-vs-zram-measured-under-memory-pressure

- Grade: B (controlled measurement)
- Bucket: linux-memory. The compressed-swap trade space measured with compressible and incompressible data: zram lz4 passes in 6.4-6.7s versus zswap zstd 15.8s versus ssd 28.5s — compression decisively beats disk for compressible workloads. Two operational landmines quantified: zram memory escapes cgroup accounting entirely (the process stays at its 1GB limit while zram uses another 1.5GB outside it — invisible pressure), and debian cloud kernels ship without CONFIG_ZSWAP so the mechanism silently does not exist. Validates the read-only zram/zswap advisory posture: the right answer is workload-and-distribution-dependent.
