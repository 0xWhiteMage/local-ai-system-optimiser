# Wave: entry 1723 (2026-12-24)

## 1723. proactive compaction reduces hugepage allocation latency 70-80x with minimal cpu overhead — original kernel patch measurements — https://lwn.net/Articles/817905/
- Grade: B+ (kernel patch measurement)
- Bucket: memory-management. The compaction_proactiveness knob's origin evidence: the 70-80x allocation-latency reduction is real but the documentation itself warns compaction moves other processes' pages causing latency spikes in unsuspecting applications. The benefit and cost land on different workloads — corroborating the doctor's read-only stance: the value of the knob depends on whether hugepage allocation or latency stability matters more, a workload property.
