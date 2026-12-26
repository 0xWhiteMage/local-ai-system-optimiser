# Wave: entry 3561 (2026-12-26)

## 3561. android measurements show page re-fault ratios up to 37 percent when background apps create memory pressure: eviction correctness failures are common in real usage not edge cases — measurement — https://usenix.org/system/files/hotstorage19-paper-liang.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The refault-rate magnitude documented on real workloads: more than a third of evicted pages get demanded again — reclaim is systematically wrong about coldness under pressure. The eviction-quality problem is not specific to datacenters. Replicates at consumer scale what production server studies find.
