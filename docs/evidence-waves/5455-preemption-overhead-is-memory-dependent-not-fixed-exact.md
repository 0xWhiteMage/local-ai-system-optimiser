# Wave: entry 5455 (2026-12-26)

## 5455. inference preemption overhead scales with cache state size because reloading kv dominates making preemption cost memory dependent and scheduling policy design constrained — queuing analysis — https://arxiv.org/html/2610.33923

- Grade: A- (queuing analysis + measurement)
- Bucket: serving-evidence. The preemption memory coupling: preemption cost grows with kv size making long context preemption increasingly expensive — analyzed.
