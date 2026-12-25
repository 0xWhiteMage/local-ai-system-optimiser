# Wave: entry 1856 (2026-12-25)

## 1856. cold start breakdown on 8x b200: 12 minutes cold versus 88 seconds warm — 531s of weight loading cold, but even warm only 31s is weights while 57s is imports, autotuning, warmup — sglang measurement — https://fergusfinn.com/blog/fast-sglang-starts/
- Grade: A- (operator measurement, production hardware)
- Bucket: serving-reliability. The cold-start anatomy on flagship hardware replicates the serverless measurement exactly: weight loading dominates cold starts but kernel-cache artifacts dominate warm ones — persistent compilation caches are the single biggest warm-start lever. 21 seconds of python imports alone. Operationally: restart-heavy deployment patterns pay import/autotune overhead every time unless caches are persisted — an os-level cache placement concern.
