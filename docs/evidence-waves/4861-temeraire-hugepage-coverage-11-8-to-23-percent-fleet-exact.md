# Wave: entry 4861 (2026-12-26)

## 4861. hugepage-aware allocation doubles hugepage coverage from 11.8 to 23 percent for releasing applications and 44.3 to 67.3 percent for non-releasing across google fleet machines making allocator design the coverage determinant — fleet measurement — https://www.usenix.org/system/files/osdi21-hunter.pdf

- Grade: A+ (fleet measurement, Google, OSDI)
- Bucket: linux-memory. The coverage limit is allocator-shaped: hugepage coverage doubles with allocator awareness making fragmentation partly an allocator artifact not os fate — 2x coverage available. allocator-owned. positive class.
