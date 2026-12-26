# Wave: entry 3329 (2026-12-26)

## 3329. linux memory watermarks are conservatively set around 1 permille of a zone: 53mb low watermark on a 60gb zone cannot timely trigger reclaim for services allocating gigabytes — analysis — https://arxiv.org/abs/2109.02922

- Grade: A- (peer-reviewed analysis)
- Bucket: linux-memory. The watermark-scale mismatch documented: default watermarks assume small allocations while modern services take gigabyte bites — reclaim starts too late and direct reclaim hits latency-critical paths. Validates the watermark_scale_factor design direction from kernel evidence: the defaults are tuned for a different era of allocation sizes.
