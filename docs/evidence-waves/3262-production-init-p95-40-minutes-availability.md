# Wave: entry 3262 (2026-12-26)

## 3262. production engine initialization alone takes mean 1.0-14.7 minutes with p95 up to 40.4 minutes across serving models: startup is an availability-class delay — measurement — https://doi.org/10.1145/3801920.3861028

- Grade: A- (production measurement)
- Bucket: serving. The scaling-lag magnitude measured in production: engine initialization — not provisioning or scheduling — dominates activation delay. Snapshot and prewarming techniques attack the largest single serving-availability cost. Capacity that takes 40 minutes to activate is not capacity for bursty workloads: headroom must be pre-warmed.
