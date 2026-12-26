# Wave: entry 3585 (2026-12-26)

## 3585. fleet measurements show zswap achieves 3x compression at median with ratios varying 2-6x by application while 31 percent of cold memory is incompressible: decompression costs 6.4 microseconds median per page — measurement — https://dl.acm.org/doi/pdf/10.1145/3297858.3304053

- Grade: A+ (warehouse-scale production measurement)
- Bucket: linux-memory. The compression heterogeneity quantified at fleet scale: savings are data-content-dependent with a third of memory resisting compression entirely — encrypted and multimedia content compresses to nothing. Effective memory expansion is workload-dependent. Compression latency competes with ssd speeds making the tier choice marginal on fast storage.
