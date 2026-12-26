# Wave: entry 3990 (2026-12-26)

## 3990. disabling automatic numa balancing reduces energy consumption by 30 percent in production supercomputing: the balancing mechanism repeatedly moves shared memory defeating thread-aware allocators — measurement — https://arxiv.org/abs/2607.22275

- Grade: A- (production measurement)
- Bucket: linux-memory. The numa balancing energy cost replicated in production: memory migration churn is both a latency and an energy problem and the interaction with allocators defeats their thread-aware design — supercomputers now expose per-job toggles because the optimum is application-specific. Numa balancing is not universally beneficial. Confirms read-only posture.
