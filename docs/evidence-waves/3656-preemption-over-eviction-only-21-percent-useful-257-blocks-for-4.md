# Wave: entry 3656 (2026-12-26)

## 3656. request-level preemption over-evicts massively with only 21 percent of reclaimed kv blocks addressing actual shortage: one event reclaimed 257 blocks to satisfy a shortage of four — measurement — https://discos.sogang.ac.kr/file/2026/intl_conf/MASCOTS_2026_S_Jang.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The over-eviction magnitude documented: reclaiming at request granularity destroys 64x more cache than needed causing recomputation spikes and slo violations — memory pressure resolution is needlessly destructive. Preemption cost is a granularity artifact not a fundamental requirement. Engine-owned but explains production latency spikes.
