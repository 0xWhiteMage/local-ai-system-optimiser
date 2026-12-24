# Wave: entry 1679 (2026-12-24)

## 1679. continuous batching admission policy is worth 14-17 seconds of mean system time: always-admitting versus never-admitting mid-batch compared exactly — modified bulk service analysis — https://www.mdpi.com/2227-7390/14/24/4719
- Grade: B+ (exact analysis, calibration not validation)
- Bucket: serving-scheduling. The mid-batch admission decision is quantified: always-admitting cuts mean time-in-system by 14s at one-fifth of capacity and 17s at half — queueing delay collapsing from 14.8s to 0.12s. Scheduling policy dominates user-visible latency at moderate load far more than hardware variation. Engine scheduling again the first-order term.
