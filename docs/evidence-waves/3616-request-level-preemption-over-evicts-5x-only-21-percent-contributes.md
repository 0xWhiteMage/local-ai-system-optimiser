# Wave: entry 3616 (2026-12-26)

## 3616. request-level preemption reclaims far more kv blocks than needed with only 21 percent of reclaimed blocks resolving actual shortages: one event reclaimed 257 blocks to satisfy a shortage of four — measurement — https://discos.sogang.ac.kr/file/2026/intl_conf/MASCOTS_2026_S_Jang.pdf

- Grade: B+ (controlled measurement)
- Bucket: serving. The preemption granularity waste quantified: all-or-nothing eviction destroys five times more kv state than necessary — every over-evicted block must be recomputed. Preemption cost is magnified by coarse granularity not just by recompute itself. Fine-grained eviction is a direct efficiency win independent of scheduling.
