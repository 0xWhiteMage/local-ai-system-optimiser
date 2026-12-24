# Wave: entry 1331 (2026-12-24)

## 1331. tensor parallelism pays 2-4x first-token penalty over pipeline even on 100gbe; asymmetric pipeline throughput edge 12-17 percent — distributed inference measurement — https://doi.org/10.1145/3820355.3820384
- Grade: A (peer-reviewed, 90-cell controlled sweep)
- Bucket: parallelism. Parallelism-strategy economics measured: per-token all-reduce collectives dominate tensor parallelism's cost (2-4x TTFT penalty vs pipeline even on fast fabric — communication frequency not bandwidth), while memory-ratio-matched asymmetric pipeline splits win 12-17% throughput. No engine wins overall: the right strategy depends on operating point, fabric and request shape — corroborating the no-universal-configuration theme.
