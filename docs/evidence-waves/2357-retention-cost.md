# Wave: entry 2357 (2026-12-25)

## 2357. provider cache retention varies invisibly and drives user cost: hit ratios fall below 50 percent after 15-30 minutes for some providers, near one hour for others — production measurement — https://data.freeinference.org/pdf/paper/from-requests-to-sessions.pdf
- Grade: A- (production measurement)
- Bucket: serving-config. Cache retention is an operational policy with direct cost impact: the same workload pays differently depending on invisible retention configuration. For self-hosted serving this is a tunable with real economics — longer retention costs memory, shorter costs recompute. Cache eviction policy is a pricing decision as much as a performance one.
