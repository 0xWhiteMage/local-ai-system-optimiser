# Wave: entry 3983 (2026-12-26)

## 3983. linux proactive reclaim has two measurable phases: cold pages reclaim nearly free then once exhausted the kernel evicts hot pages that fault back immediately producing a cost loop with zero memory savings — measurement — https://arxiv.org/abs/2612.02176

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The reclaim stopping point mechanism documented: after cold memory is exhausted continued reclaim pressure degenerates into evict-refault cycles consuming cpu while saving nothing — reclaim effectiveness has a hard floor determined by object layout. Memory pressure beyond the cold boundary is pure waste. Aggressive reclaim is self-defeating.
