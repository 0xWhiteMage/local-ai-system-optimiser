# Wave: entry 3859 (2026-12-26)

## 3859. request-level preemption over-evicts because memory shortage needs blocks not requests: block-level reclamation eliminates over-eviction entirely and cuts recompute step latency 300ms to 113ms — measurement — https://discos.sogang.ac.kr/file/2026/intl_conf/MASCOTS_2026_S_Jang.pdf

- Grade: B+ (controlled measurement)
- Bucket: serving. The preemption-granularity fix quantified: evicting an entire request when only a few kv blocks are needed is structural waste — fine-grained reclamation improves slo satisfaction up to 1.87x. Preemption cost is granularity-dependent. Engine memory management precision determines preemption damage.
