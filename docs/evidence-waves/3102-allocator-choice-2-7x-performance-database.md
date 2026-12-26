# Wave: entry 3102 (2026-12-26)

## 3102. memory allocator choice changes query engine performance 2.7x on multi-socket hardware: allocation is a first-order performance variable for memory-intensive services — comprehensive measurement — https://www.adms-conf.org/2019-camera-ready/durner_adms19.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: memory-internals. The allocator lever quantified at application scale: the same binary with different ld_preload spans nearly 3x — allocation strategy interacts with numa topology, thread count, and object lifetime patterns. Explains part of cross-deployment performance variance: distributions ship different allocator defaults. Allocator selection is an unmeasured environmental variable in most inference benchmarks.
