# Wave: entry 5036 (2026-12-26)

## 5036. ollama 0.40.17 on macos m4 pro mlx cuts token generation 50 percent plus with constant cache misses despite 8-hour keep-alive making engine upgrades a regression risk — production incident — https://github.com/ollama/ollama/issues/19866

- Grade: C+ (user production incident, reproducible)
- Bucket: apple. The engine regression risk: point releases break caching and halve throughput making engine version pinning a stability practice — regression documented. engine-owned.
