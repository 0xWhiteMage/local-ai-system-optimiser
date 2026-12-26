# Wave: entry 4625 (2026-12-26)

## 4625. linux memory watermarks are conservatively set at around 1 permille of a memory zone with low and high watermarks of only 53-64mb on a 60gb zone too small to timely trigger reclaim for workloads consuming gigabytes — measurement — https://arxiv.org/abs/2109.02922

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The watermark scale mismatch documented: default watermarks assume megabyte-scale allocation patterns making them structurally mistimed for modern gigabyte-scale inference workloads — 1 permille default. Mistimed for gb scale. Reclaim too late.
