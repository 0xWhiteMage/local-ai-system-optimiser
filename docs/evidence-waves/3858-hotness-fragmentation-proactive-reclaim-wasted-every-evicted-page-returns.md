# Wave: entry 3858 (2026-12-26)

## 3858. hotness fragmentation limits proactive reclaim: object placement interleaves hot and cold pages so every evicted page returns within the settle window making reclaim pure overhead — measurement — https://arxiv.org/abs/2612.02176

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The reclaim-futility mechanism documented: memory objects interleave hot and cold data at sub-page granularity so page-granular eviction cannot separate them — proactive reclaim fights a losing battle when placement is adversarial. Interval slowdowns reach 3.5x baseline during reclaim episodes. Reclaim effectiveness is object-placement-dependent.
