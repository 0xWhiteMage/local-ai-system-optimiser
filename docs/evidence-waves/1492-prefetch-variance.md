# Wave: entry 1492 (2026-12-24)

## 1492. prefetching can yield 2.7x or nothing depending on access-pattern structure: hardware prefetchers under-exploit even regular short streams — prefetch effectiveness analysis — https://people.ac.upc.edu/fcazorla/articles/vjimenez_pact_2012.pdf
- Grade: A (peer-reviewed)
- Bucket: cpu-microarchitecture. Prefetching's variance is extreme: 2.7x speedup on milc, 15% on memory-streaming workloads, nothing on prefetch-insensitive ones — and hardware prefetchers under-exploit even regular patterns when streams are short. Memory-access-pattern structure determines whether the hardware helps: memory-bound inference access patterns (large strided weight reads) sit in the sensitive regime.
