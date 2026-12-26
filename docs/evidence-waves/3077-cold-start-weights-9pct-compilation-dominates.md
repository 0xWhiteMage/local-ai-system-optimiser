# Wave: entry 3077 (2026-12-26)

## 3077. weight loading is only 6.9 of 74.3 seconds of engine cold start: compilation 24.4s, engine initialization 17.2s, kv profiling 12.6s dominate — measurement — https://arxiv.org/abs/2611.16180

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The startup cost anatomy: model weight io is a minor fraction of cold-start time — the optimization targets are compilation and initialization, not the disk. Explains why loading-path optimizations show diminishing returns in end-to-end serving startup: the loading literature optimizes the small part. Cold start is a compute problem, not an io problem.
