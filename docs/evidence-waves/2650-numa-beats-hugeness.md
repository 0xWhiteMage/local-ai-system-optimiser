# Wave: entry 2650 (2026-12-25)

## 2650. numa locality beats hugepage size for access latency: kernel developers confirm local base pages outperform remote hugepages on every platform tested — kernel measurement — https://lists.openwall.net/linux-kernel/2019/05/31/975
- Grade: A- (kernel developer measurement)
- Bucket: memory-management. The placement versus page size hierarchy established: numa locality is more important than huge pages — when the two conflict choose locality. Combined with the hugepage allocation fallback bugs, thp on multi node systems can actively force remote placement or local swapping. More evidence the thp numa interaction is treacherous — the kernel's own heuristics were wrong for years.
