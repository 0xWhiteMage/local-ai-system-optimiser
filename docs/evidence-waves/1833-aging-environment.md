# Wave: entry 1833 (2026-12-25)

## 1833. software aging differs by execution environment: cpu inference shows monotonic memory growth across all models while gpu inference shows bounded oscillations with driver-level resets — but host ram still ages — 48-hour measurement — https://doi.org/10.1016/j.jss.2025.112653
- Grade: A- (controlled long-running measurement)
- Bucket: serving-reliability. Aging is environment-specific: gpu users see driver-level bounding while host ram still leaks, cpu users see unbounded growth. Monitoring must match the execution environment — gpu memory stability does not mean the server is healthy. Validates periodic-restart posture with nuance: the restart cadence depends on where your aging accumulates.
