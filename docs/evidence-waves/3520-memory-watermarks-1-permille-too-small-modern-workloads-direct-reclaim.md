# Wave: entry 3520 (2026-12-26)

## 3520. linux memory watermarks default to about one permille of the zone — 53-64mb on a 60gb zone — too small to trigger background reclaim in time for services consuming hundreds of megabytes per allocation — measurement — https://arxiv.org/abs/2109.02922

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The watermark sizing mismatch quantified: the default headroom was calibrated for small allocations while modern inference and data services allocate gigabytes in bursts — background reclaim starts too late by construction and allocation falls into synchronous direct reclaim. Validates the watermark-headroom target mechanism at the sizing level.
