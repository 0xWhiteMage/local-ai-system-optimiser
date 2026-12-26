# Wave: entry 3916 (2026-12-26)

## 3916. linux memory watermarks are conservatively set at about one permille of a memory zone — 53mb low on a 60gb zone — too small to timely trigger reclaim for workloads consuming gigabytes: direct reclaim results — measurement — https://arxiv.org/abs/2109.02922

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The watermark sizing problem quantified: default watermarks assume memory consumers are small while real workloads allocate gigabytes instantly exhausting the margin — asynchronous reclaim never gets ahead. Validates the watermark_scale_factor remediation target. Watermark defaults are miscalibrated for modern workload sizes.
