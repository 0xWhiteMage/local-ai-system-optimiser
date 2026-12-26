# Wave: entry 4665 (2026-12-26)

## 4665. a scattered memory layout at only 5 percent hot fraction appears to the kernel as an almost fully active 4gb working set because hotness fragmentation poisons every page making reclaimability layout-determined not content-determined — measurement — https://arxiv.org/abs/2612.02176

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The hotness fragmentation mechanism: scattered hot objects poison entire pages making a mostly-cold workload unreclaimable because the kernel sees page-granular hotness — 5 percent hot unclaimable. page-granular. layout decides.
