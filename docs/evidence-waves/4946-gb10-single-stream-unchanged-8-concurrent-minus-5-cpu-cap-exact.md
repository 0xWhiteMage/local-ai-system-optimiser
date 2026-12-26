# Wave: entry 4946 (2026-12-26)

## 4946. cpu performance-core capping leaves single-stream inference speed unchanged while 8 concurrent streams degrade 5 percent making the cpu cap cost concurrency-dependent — measurement — https://artifacts.nacyot.com/dgx-spark-node-setup-en/

- Grade: B+ (controlled measurement)
- Bucket: gb10. The cpu cap cost shape: single-user interactive inference pays nothing while batched serving pays 5 percent making the cap correct for single-user boxes — workload-dependent downside bounded. validated opt-in.
