# Wave: entry 2797 (2026-12-26)

## 2797. 10x fewer tlb misses for 2.5 percent more tokens: hugepages on cpu inference measured with rotation and replication — small but real benefit — controlled measurement — https://ardecode.github.io/llm/inference/benchmarking/2026/11/14/hugepages-cpu-inference/

- Grade: B+ (controlled measurement with honest correction)
- Bucket: cpu-inference. The honest magnitude of hugepage benefit on cpu inference: tlb misses drop an order of magnitude yet decode gains only 2.5 percent — the counter improvement does not translate proportionally because decode is bandwidth-bound not tlb-bound. Measurement micro-optimizations deliver micro-results when the bottleneck is elsewhere. Author also documents a kmp_blocktime confound correction — instrumentation honesty as methodology.
