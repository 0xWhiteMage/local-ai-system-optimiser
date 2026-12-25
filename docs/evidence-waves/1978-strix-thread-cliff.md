# Wave: entry 1978 (2026-12-25)

## 1978. strix halo 32-thread decode collapse replicated by second operator: tg128 falls 22.66 to 2.16 tok/s at 32 threads while 8-16 threads are statistically flat — reproduced across two rocm builds — controlled sweep — https://slb350.github.io/strix-benchmarks/
- Grade: A (controlled sweep, reproduced across builds, independent replication)
- Bucket: cpu-topology. The thread cliff is now multiply-replicated on target hardware with a controlled thread-count sweep isolating the trigger: the collapse is specific to high thread counts, not gradual — flat until the edge then 10x down. Standard "use all threads" guidance silently selects the worst operating point. Thread count on strix halo is a correctness-critical configuration, not a tuning detail — and the optimum (10) matches the quant author's published range. Confirms the shape of the earlier OpenMP barrier contention evidence on independent hardware.
