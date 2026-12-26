# Wave: entry 3326 (2026-12-26)

## 3326. disabling the second socket dramatically improves most benchmarks regardless of subscription level: cross-socket l3 coherence traffic single-handedly accounts for the difference — measurement — https://pradyun.net/static/scheduler_profiling.pdf

- Grade: B+ (rigorous measurement)
- Bucket: linux-scheduler. The socket-count paradox measured: more hardware makes workloads slower because coherence traffic dominates — even latency-optimized schedulers cannot fix placement physics. Rfo misses per kilo-instruction jump dramatically going 1s to 2s in data-sharing workloads. Explains why single-socket machines punch above their weight: coherence is free within one socket.
