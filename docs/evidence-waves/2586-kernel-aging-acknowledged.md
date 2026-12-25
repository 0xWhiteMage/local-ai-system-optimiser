# Wave: entry 2586 (2026-12-25)

## 2586. kernel documentation acknowledges hugepage allocation grows expensive as system ages: compaction copies memory to free contiguous regions — vendor kernel documentation — https://docs.kernel.org/admin-guide/mm/transhuge.html
- Grade: A- (kernel documentation)
- Bucket: memory-management. The kernel's own documentation states the fragmentation aging problem: hugepage allocation cost grows with system age as compaction must shuffle memory. The thp tradeoff is documented by the kernel itself as time dependent — supporting the conservative default since long running inference hosts accumulate fragmentation.
