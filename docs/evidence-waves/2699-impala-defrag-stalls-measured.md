# Wave: entry 2699 (2026-12-26)

## 2699. apache impala documents thp defrag madvise stalling hash table builds in direct compaction: 14-18 percent workload cost, 177k-201k compaction stalls counted, zero with defer — vendor production measurement — https://issues.apache.org/jira/browse/IMPALA-15838

- Grade: A- (vendor production measurement)
- Bucket: linux-memory. The defrag-mode distinction quantified in production: with defrag=madvise, faults in hugepage-marked memory compact synchronously and the stalls land exactly on the latency-critical path — TPC-DS q72 -14 percent, TPC-H -9.3 percent with defer, and the kernel counters confirm the mechanism (177k-201k stalls versus zero). Direct validation of the compaction-stall doctor detection shipped today: compaction stalls are the measurable signature of this failure class, and the uptime-fragmentation interaction explains why freshly booted benchmark hosts never reproduce it.
