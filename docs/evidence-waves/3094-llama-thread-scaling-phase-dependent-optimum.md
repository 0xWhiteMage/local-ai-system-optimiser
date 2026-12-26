# Wave: entry 3094 (2026-12-26)

## 3094. decode scalability follows memory bandwidth not core count while prefill scales to all threads: optimal thread count is phase-dependent on the same machine — cross-architecture measurement — https://postprint.net/sources/01a2a836-fd44-7072-a4f1-1ca78188e478

- Grade: B+ (controlled cross-architecture measurement)
- Bucket: cpu-inference. The thread-count split documented: decode saturates early on narrow-memory systems but keeps scaling on wide ones (m4 scales near core count, single-channel x86 saturates in a few threads) — one machine wants different thread counts per phase. Explains contradictory thread-count advice in the community: the answer depends on the memory system width and the workload phase.
