# Wave: entry 1319 (2026-12-24)

## 1319. unmovable allocations are 7 percent of memory but occupy 34 percent of 2m blocks: meta production fragmentation measurement — reliable hugepage allocator — https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2304.2/03147.html
- Grade: A (production fleet measurement, Meta-scale sample)
- Bucket: fragmentation. Production fragmentation anatomy: unmovable allocations average under 7% of memory yet occupy 34% of 2M blocks — tiny kernel pins poison hugepage-sized regions wholesale, and servers fragment within the first hour (20 minutes of build load suffices). Meanwhile 4k-page TLB misses consume ~20% of execution cycles. Hugepage reliability is a fragmentation-management problem, not an allocation-time one.
