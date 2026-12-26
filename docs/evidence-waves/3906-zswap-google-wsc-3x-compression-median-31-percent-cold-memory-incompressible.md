# Wave: entry 3906 (2026-12-26)

## 3906. zswap achieves 3x compression at median across google warehouse-scale fleet but 31 percent of cold memory is incompressible: multimedia and encrypted content does not compress even when cold — measurement — https://dl.acm.org/doi/pdf/10.1145/3297858.3304053

- Grade: A (asplos warehouse-scale measurement)
- Bucket: linux-memory. The zswap fleet economics quantified: memory savings depend on data compressibility which is workload-property not configuration — a third of cold memory resists compression entirely. Compression-based memory reclamation has a workload-dependent ceiling. Zswap effectiveness is data-shaped.
