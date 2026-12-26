# Wave: entry 5734 (2026-12-26)

## 5734. hugepage backed memory speeds gpu transfers 1.96x at 2mb but is neutral 0.97x at 256mb and marginal 1.11x at 1gb making hugepages irrelevant for the large transfers that dominate kv offload — reproducible measurement — https://github.com/LMCache/LMCache/issues/1445

- Grade: B (reproducible user measurement)
- Bucket: memory-evidence. The hugepage size dependence: tlb savings matter only for small transfers while bulk kv movement is bandwidth bound making hugepages a non lever for offload — measured honest negative.
