# Wave: entry 1821 (2026-12-25)

## 1821. proactive reclaim reports success while saving nothing: once cold pages exhaust, the kernel evicts hot pages that fault back within the window — 32800 of 32768 pages return, interval slowdown 1.3-2.7x — hotness fragmentation measurement — https://arxiv.org/abs/2612.02176
- Grade: A (controlled mechanism measurement)
- Bucket: memory-management. The memory.reclaim interface lies by design: it reports pages reclaimed, not memory saved. Hotness fragmentation means cold and hot pages share the same physical pages, so reclaim beyond the truly-cold fraction is a zero-sum eviction-refault cycle that the success metric cannot see. Directly relevant to cgroup memory.high throttle semantics: the throttle pressure is doing exactly this work when hot fractions are high — measured evidence for why crossing memory.high degrades quadratically rather than linearly.
