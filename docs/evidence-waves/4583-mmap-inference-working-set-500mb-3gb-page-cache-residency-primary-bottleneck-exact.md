# Wave: entry 4583 (2026-12-26)

## 4583. mmap-based inference performs large predominantly sequential scans with effective working sets of 500mb to over 3gb making dram page-cache residency the primary bottleneck not io interface choice — measurement — https://doi.org/10.1109/icaiic68212.2026.11454159

- Grade: B+ (controlled measurement, ftrace kernel tracing)
- Bucket: linux-memory. The mmap bottleneck identified: sustained inference requires keeping model weights resident because eviction causes repeated major faults — memory capacity not io interface determines performance — residency is the wall. Eviction refaults. Capacity decides.
