# Wave: entry 6524 (2026-12-26)

## 6524. measured comparison on epyc compile workload finds zswap lz4 completing in 8h28 versus zram lz4 10h07 with zswap zstd 8h57 and zswap lzo 9h11 — reproducible user measurement — https://openbenchmarking.org/result/2605157-NE-EPYCZRAMZ90&grs

- Grade: B (reproducible user measurement)
- Bucket: swap evidence: zram slower than zswap on memory pressure compile workloads in this measurement contradicting assumptions of equivalence — swap evidence.
