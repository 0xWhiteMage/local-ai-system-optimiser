# Wave: entry 1102 (2026-12-24)

## 1102. decode does not see the platform: gen4/DDR4 vs gen5/DDR5 hosts tie single-stream decode with identical GPUs — puretensor PT-R-2026-033 — https://puretensor.ai/papers/PT-R-2026-033_Decode_Does_Not_See_The_Platform_v1.0.pdf
- Grade: A- (controlled paired-node measurement, same GPUs/driver/clocks/containers, concurrency sweep)
- Bucket: platform-sensitivity. Two RTX PRO 6000 pairs on Gen5/DDR5 vs Gen4/DDR4 hosts: single-stream decode tied (42.3 vs 41.7 tok/s); the older node fell only 7-9% behind at 32-64 concurrent requests, 12% on prefill-heavy runs, 13-31% in median TTFT — platform upgrades buy prefill and concurrency headroom, not decode speed. A $16k memory upgrade would have bought nothing for single-stream use.
