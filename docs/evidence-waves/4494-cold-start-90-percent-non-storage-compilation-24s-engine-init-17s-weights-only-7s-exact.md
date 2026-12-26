# Wave: entry 4494 (2026-12-26)

## 4494. cold start is 90 percent non-storage with compilation taking 24.4 seconds engine initialization 17.2 and kv profiling 12.6 versus weight loading only 6.9 of 74.3 total — measurement — https://arxiv.org/html/2611.16180

- Grade: A- (peer-reviewed measurement, MLSys)
- Bucket: serving. The cold start structure final: compilation and initialization dominate making autoscaling lag structural not storage-fixable — cold start is 90 percent software. Compilation dominates. Not storage.
