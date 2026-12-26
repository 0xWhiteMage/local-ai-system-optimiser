# Wave: entry 3106 (2026-12-26)

## 3106. linux filesystem choice measurably affects inference cold-start latency with clear cold-cache differences that vanish warm: startup is storage-configuration-dependent — controlled measurement — https://journal.kci.go.kr/kiots/archive/articleView?artiId=ART003353362

- Grade: B (controlled measurement)
- Bucket: storage-io. The filesystem variable documented for inference: metadata handling and readahead behavior differ across filesystems enough to move model loading time — an unmeasured environmental factor in most benchmarks. Warm-cache convergence confirms the mechanism is cache-population cost, not steady-state io. Deployment storage configuration is a startup-performance decision.
