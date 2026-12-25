# Wave: entry 2584 (2026-12-25)

## 2584. cbmm cost benefit analysis of hugepage use: fragmented systems significantly worse for all workloads — hugepage benefit depends on memory state — atc measurement — https://www.usenix.org/system/files/atc22-mansi.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: memory-management. The hugepage economics paper: benefits measured on fresh unfragmented systems overstate production value — fragmentation inverts the cost benefit. Hugepage policy value is uptime and memory-state dependent: yet another replication that the thp answer is system state dependent, validating the experimental user selectable tier.
