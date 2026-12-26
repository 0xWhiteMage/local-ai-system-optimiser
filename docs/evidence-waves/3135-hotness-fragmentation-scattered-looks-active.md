# Wave: entry 3135 (2026-12-26)

## 3135. a scattered memory layout at 5 percent hot fraction looks to the kernel like a fully active working set: object placement determines reclaimability more than actual usage — measurement — https://arxiv.org/abs/2612.02176

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The reclaimability illusion mechanized: the kernel reclaims pages not objects, so one hot object per page defeats memory compression entirely — packed layouts reclaim 50-70 percent where scattered ones reclaim 0-3 percent. Memory pressure response depends on application memory layout, not just memory pressure. Explains why some applications compress well under zswap and others not at all.
