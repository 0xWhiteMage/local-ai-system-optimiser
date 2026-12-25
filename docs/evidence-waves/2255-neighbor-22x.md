# Wave: entry 2255 (2026-12-25)

## 2255. multi-tenant neighbors degrade memcached tail latency 22x: burstable memory-intensive neighbors worst — production-relevant measurement — https://doi.org/10.1145/3472883.3486997
- Grade: A- (controlled measurement)
- Bucket: interference. The noisy-neighbor magnitude quantified: co-located memory-intensive workloads destroy tail latency even without direct resource caps — shared memory subsystem contention. Inference sharing a host with memory-hungry neighbors pays latency costs regardless of cgroup isolation. Relevant to co-running guidance: memory-bandwidth neighbors are the worst kind for inference.
