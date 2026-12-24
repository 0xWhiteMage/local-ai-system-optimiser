# Wave: entry 1387 (2026-12-24)

## 1387. context-switch indirect costs dominate: direct cost 3.8 microseconds but cache-pollution indirect cost reaches 203-1000 microseconds when working sets exceed cache — quantified measurement — https://www.cs.rochester.edu/~kshen/papers/expcs2007.pdf
- Grade: A (peer-reviewed controlled measurement)
- Bucket: scheduling. The true cost of a context switch: direct cost is 3.8us, but the indirect cost — cache and TLB pollution — ranges 4-203us depending on working-set size relative to cache. When combined datasets fit in cache, switching is nearly free; when they don't, each switch costs 50x the direct price. Scheduler-frequency costs are workload-memory-shape-dependent: inference threads with multi-GB working sets pay maximum pollution per switch.
