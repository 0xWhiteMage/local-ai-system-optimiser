# Wave: entry 1886 (2026-12-25)

## 1886. core pinning is the strongest single co-location mitigation but costs 17-28 percent degradation even so: six dedicated cores per gpu per nvidia's own configuration guide — blink measurement — https://arxiv.org/html/2604.07609
- Grade: A- (controlled measurement)
- Bucket: interference. Even the strongest mitigation leaves substantial degradation: pinning eliminates migrations and direct preemption but not shared memory system interference. nvidia vendor-documented minimum of six physical cores per gpu for certified systems — the host-cpu provisioning ratio is vendor guidance. Realistic traffic shows pinning alone cannot isolate memory-bound inference — consistent with the sm-partition evidence: isolation of compute does not isolate memory.
