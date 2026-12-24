# Wave: entry 1087 (2026-12-24)

## 1087. hotness fragmentation: proactive reclaim evicts pages that all fault back, interval slowdown 1.3-2.7x — arxiv 2612.02176 — https://arxiv.org/abs/2612.02176
- Grade: A- (controlled experimental study)
- Bucket: memory-reclaim. cgroup memory.reclaim under hotness fragmentation evicted pages that uniformly faulted back within the settle window — steady-state near 1.0 but median interval slowdown 1.3-2.7x. Direct evidence that proactive reclaim can be pure churn when hot/cold pages are interleaved, relevant to memory.high-style tuning advice.
