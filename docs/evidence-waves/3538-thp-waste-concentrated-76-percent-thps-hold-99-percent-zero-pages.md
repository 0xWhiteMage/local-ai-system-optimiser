# Wave: entry 3538 (2026-12-26)

## 3538. the least-utilized hugepages comprise 76 percent of all thps and hold 99 percent of zero pages: thp memory waste concentrates in barely-used allocations across production workloads — measurement — https://lkml.iu.edu/hypermail/linux/kernel/2208.3/02562.html

- Grade: B+ (kernel developer production measurement)
- Bucket: linux-memory. The thp waste distribution quantified: a small fraction of fully-used hugepages deliver the benefit while the long tail of barely-touched ones carry pure overhead — de-bloating the tail recovers most waste without touching the benefit. The rss amplification mechanism nailed: sparsely-populated 2mb regions. Thp value is utilization-bimodal not uniform.
