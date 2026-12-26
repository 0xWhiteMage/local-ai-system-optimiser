# Wave: entry 3917 (2026-12-26)

## 3917. 31 percent of all evicted pages are re-faulted back in under common android use cases: default reclaim evicts the wrong pages a third of the time causing severe thrashing — measurement — https://rausavar.github.io/pubs/liang_atc20.pdf

- Grade: A (usenix atc measurement)
- Bucket: linux-memory. The reclaim-accuracy failure quantified: a third of eviction decisions are wrong by the kernels own subsequent behavior — reclaim selection quality is poor under real workloads not just pathological ones. Memory management is guessing and guessing badly. Eviction accuracy is a first-order performance variable.
