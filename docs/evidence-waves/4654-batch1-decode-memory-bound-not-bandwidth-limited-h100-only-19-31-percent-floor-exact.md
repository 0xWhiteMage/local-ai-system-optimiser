# Wave: entry 4654 (2026-12-26)

## 4654. batch-1 decode achieves only 19-31 percent of the theoretical bandwidth floor on h100 rising to 72-81 percent on l4 making decode memory-bound but not bandwidth-limited with kernel launch and occupancy gaps dominating — measurement — https://arxiv.org/html/2605.30571

- Grade: A- (controlled measurement, 44 cells)
- Bucket: gpu. The decode efficiency gap quantified: memory-bound does not mean bandwidth-saturated with h100 achieving a fifth of its floor because launch overheads dominate making host optimization the decode lever — 20 percent of floor. launch-bound. headroom exists.
