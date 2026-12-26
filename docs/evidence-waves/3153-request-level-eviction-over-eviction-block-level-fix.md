# Wave: entry 3153 (2026-12-26)

## 3153. request-level preemption over-evicts: reclaiming an entire kv cache when only a few blocks are needed causes unnecessary recomputation and tpot spikes — measurement — https://discos.sogang.ac.kr/file/2026/intl_conf/MASCOTS_2026_S_Jang.pdf

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The eviction-granularity refinement: memory pressure response at request granularity destroys far more work than necessary — block-level reclamation improves slo satisfaction 1.87x purely by evicting less. Another replication that memory management efficiency is granularity-dependent: coarse reclamation wastes exactly the work fine reclamation preserves.
