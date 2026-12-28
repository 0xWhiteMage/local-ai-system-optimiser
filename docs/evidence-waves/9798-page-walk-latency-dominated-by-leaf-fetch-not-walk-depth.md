# Wave: entry 9798 (2026-12-26)

## 9798. Linux-implemented full-system simulation across memory-intensive workloads: virtual-memory translation latency is frequently dominated by fetching leaf-level page table entries — numerous and poorly cached — rather than by walk depth, so compressing PTEs 4x through tiny-pointer encoding improves page-walk-cache utilization and data-cache locality across all levels, achieving geometric-mean page-walk speedup 1.58x and execution speedup 1.17x while prior work focused on shortening walks. Translation overhead scales with memory capacity growth: as systems reach terabytes, the page-table structures themselves become a memory-hierarchy problem, and locality of metadata matters as much as locality of data. Optimisation targets must be chosen by where latency actually accrues — the intuitive target, walk depth, was not the binding constraint. https://arxiv.org/abs/2612.38019

- Grade: B+
- Bucket: memory-hierarchy
