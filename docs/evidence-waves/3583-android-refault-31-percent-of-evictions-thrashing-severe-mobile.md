# Wave: entry 3583 (2026-12-26)

## 3583. android measurements show 31 percent of all evicted pages are later re-faulted: page thrashing is severe under common use even without extreme pressure — measurement — https://files.usenix.org/s3fs-public/cdn/atc20-liang-yu_0.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The thrashing prevalence quantified on consumer workloads: nearly a third of eviction decisions are wrong under ordinary use — reclaim quality is poor at scale. Re-faults cost 100x latency versus memory hits making the error expensive. Eviction correctness is an unsolved systems problem not an edge case.
