# Wave: entry 2765 (2026-12-26)

## 2765. upstream reliable hugepage allocator: allocation time minus 45 percent, thp fault fallback minus 75 percent, alloc stall minus 73 percent, direct compaction scanned minus 70 percent — kernel improvement measurements — https://lwn.net/Articles/1014193/

- Grade: A- (upstream kernel measurement)
- Bucket: linux-memory. The kernel is fixing the allocation-latency problem at source: upstream allocator work halves hugepage allocation time and collapses fallback rates — meaning host fragmentation behavior differs materially by kernel version. Compaction-stall counts on a current kernel are not comparable to older measurements, and the problem this project's detection surfaces may shrink upstream. Kernel version is a confound in every fragmentation measurement — another dimension of the no-universal-answer evidence.
