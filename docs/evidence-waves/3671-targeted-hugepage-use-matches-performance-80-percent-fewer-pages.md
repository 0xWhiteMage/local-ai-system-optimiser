# Wave: entry 3671 (2026-12-26)

## 3671. cost-aware hugepage promotion matches linux performance while using 80 percent fewer hugepages: indiscriminate promotion wastes contiguous memory and promotion overhead without corresponding benefit — measurement — https://www.usenix.org/system/files/atc22-mansi.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The promotion inefficiency documented: linux backs almost all memory with hugepages when only a targeted subset delivers the benefit — the excess costs contiguity bloat and compaction without performance. Hugepage value is concentrated in hot regions not uniform. Validates why blanket always-on is wrong even where hugepages help.
