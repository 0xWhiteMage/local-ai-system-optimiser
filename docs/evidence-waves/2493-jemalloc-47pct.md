# Wave: entry 2493 (2026-12-25)

## 2493. jemalloc cut production python service memory 47 percent: glibc arena retention is load driven and never reversed by idle — production measurement — https://www.refine.ink/blog/jemalloc-fragmentation
- Grade: B+ (production measurement with mechanism verification)
- Bucket: memory-management. The python-serving memory ratchet quantified in production: rss grows with traffic peaks and never falls — python reports 0.5mb retained while kernel shows 113mb. malloc trim recovers some; jemalloc prevents it structurally. Inference servers in python inherit this ratchet: long-running serving inflates memory footprint independent of model size. Allocator selection is an operational memory optimization with measured 47 percent effect.
