# Wave: entry 1405 (2026-12-24)

## 1405. unmovable-page migration causes 57-4702ms latency spikes in mysql; eliminating liu migration cuts the worst case to 16-156ms — illuminator measurement — https://apanwariisc.github.io/publications/asplos-2018-illuminator/illuminator-asplos18.pdf
- Grade: A (peer-reviewed)
- Bucket: fragmentation. The fragmentation-latency causal chain measured end-to-end: hugepage allocation latency depends on how many unmovable-polluted blocks the migrate scanner encounters — Linux maximum latencies ranged 57-4702ms across identical iterations (variance driven by fragmentation state), versus 16-156ms when unmovable migration is prevented. Tail-latency variance IS fragmentation variance: same binary, same load, 80x difference driven purely by memory layout.
