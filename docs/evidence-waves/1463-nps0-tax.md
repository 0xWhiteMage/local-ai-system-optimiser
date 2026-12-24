# Wave: entry 1463 (2026-12-24)

## 1463. nps0 uniform memory access costs 90 nanoseconds of dram latency on modern epyc: bandwidth gain doesn't reach latency-sensitive workloads — turin measurement — https://chipsandcheese.com/p/evaluating-uniform-memory-access
- Grade: B+ (controlled hardware measurement, respected outlet)
- Bucket: numa. The uniform-memory tax measured on current hardware: NPS0 mode raises DRAM latency past 220ns — nearly 90ns worse than NPS1 — because every access averages across all memory controllers including remote ones. The doubled controller count helps bandwidth but the latency penalty means uniform mode doesn't help latency-sensitive workloads like inference decode. NUMA-hiding modes trade exactly the wrong direction for memory-latency-bound work.
