# Wave: entry 2868 (2026-12-26)

## 2868. kernel readahead optimization history: upfront triggering helps sequential workloads, lazy triggering helps random — the same change gave 26 percent improvement on one workload and 10x regression on the other — classic kernel measurement — https://www.kernel.org/doc/ols/2004/ols2004v2-pages-105-116.pdf

- Grade: A- (kernel measurement, foundational)
- Bucket: storage-io. The original readahead lesson from 2004: one optimization improved a database workload 26 percent while regressing sequential io 10x — adaptive logic was invented because no static policy serves both access patterns. Two decades old and the same shape as every modern finding: io tuning direction inverts with access pattern. The readahead default is a compromise, not an optimum.
