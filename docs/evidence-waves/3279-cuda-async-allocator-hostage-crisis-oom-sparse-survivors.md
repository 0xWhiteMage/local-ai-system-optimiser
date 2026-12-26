# Wave: entry 3279 (2026-12-26)

## 3279. the asynchronous cuda allocator suffers a hostage crisis: sparse surviving allocations pin superblocks causing oom even when user-visible allocations are minimal — measurement — https://doi.org/10.1109/ipdpsw71298.2026.00026

- Grade: A- (peer-reviewed measurement)
- Bucket: memory-management. The allocator fragmentation pathology quantified: the fast allocator trades memory safety for latency — oom can occur with plenty of logically free memory because physical blocks cannot be reclaimed. Explains mysterious inference ooms at low apparent usage: the allocator's internal state, not the application's footprint, determines failure. Memory monitoring must account for allocator pinning.
