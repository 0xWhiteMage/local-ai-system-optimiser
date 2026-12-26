# Wave: entry 4342 (2026-12-26)

## 4342. request-level preemption produces pure-recompute step latency over 300ms causing tpot spikes and slo violations with over-eviction eliminating entire kv caches when only a few blocks are needed — measurement — https://discos.sogang.ac.kr/file/2026/intl_conf/MASCOTS_2026_S_Jang.pdf

- Grade: A- (controlled measurement)
- Bucket: serving. The preemption cost quantified: request-granularity eviction wastes massive recompute making preemption granularity a first-order latency factor — eviction overkills. Blocks suffice. Granularity is cost.
