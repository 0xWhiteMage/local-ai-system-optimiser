# Wave: entry 3974 (2026-12-26)

## 3974. memory bandwidth on amd rome saturates with only 3 cores per ccx: bandwidth-limited workloads gain nothing from additional cores making core count irrelevant beyond the saturation point — measurement — https://research.spec.org/icpe_proceedings/2022/proceedings/p165.pdf

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The bandwidth saturation core-count quantified: a handful of cores can exhaust memory bandwidth meaning decode-style memory-bound work does not benefit from more parallelism — thread count beyond saturation wastes power without throughput. Memory-bound scaling has a hard ceiling. Bandwidth is the constraint not cores.
