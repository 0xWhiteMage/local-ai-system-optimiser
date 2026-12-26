# Wave: entry 4422 (2026-12-26)

## 4422. compute energy scales linearly with output length while attention kv-cache reads grow quadratically becoming increasingly significant at longer outputs: energy component scaling diverges — measurement — https://arxiv.org/html/2607.26571v1

- Grade: B+ (analytical + controlled measurement)
- Bucket: serving. The energy component divergence documented: attention memory traffic grows superlinearly while compute stays linear making long-generation energy memory-dominated — attention scales quadratically. Compute is linear. Memory dominates long.
