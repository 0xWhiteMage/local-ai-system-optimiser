# Wave: entry 3504 (2026-12-26)

## 3504. proactive compaction reduces 95th-percentile hugepage allocation latency 78-fold on fragmented memory and cuts a 27-minute java allocation workload to 4 minutes: background compaction beats on-demand — measurement — https://lwn.net/Articles/817905/

- Grade: A- (kernel developer measurement)
- Bucket: linux-memory. The proactive-compaction benefit quantified by its author: moving compaction off the allocation critical path eliminates the direct-compaction latency spikes — background work during idle beats synchronous work during allocation. The tradeoff is continuous cpu cost versus allocation stalls. Validates the compaction machinery value while confirming allocation-path compaction is the harmful one.
