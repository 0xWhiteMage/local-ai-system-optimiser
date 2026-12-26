# Wave: entry 3926 (2026-12-26)

## 3926. linux swap tail latency is up to 27x worse than achievable because application threads suffer lock contention during direct reclaim even with parallel nvme arrays: swap is software-bound not device-bound — measurement — https://nllqi2fkfy-prod.usenix.org/system/files/fast26-ahn.pdf

- Grade: A (usenix fast measurement)
- Bucket: linux-memory. The swap bottleneck relocated: fast storage does not fix swap because the kernel swap path itself serializes — lock contention in direct reclaim dominates. Swap performance is a kernel-software problem not a hardware problem. Modern swap systems need redesign not faster disks.
