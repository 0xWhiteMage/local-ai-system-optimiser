# Wave: entry 2339 (2026-12-25)

## 2339. schedutil wins burst preprocessing workloads: fastest mean runtime beating even performance governor — io-wait-aware frequency selection — measured — https://doi.org/10.1117/12.3121320
- Grade: B+ (controlled measurement)
- Bucket: power. The governor answer is workload-shape-dependent: for burst-io-mixed workloads the scheduler-aware governor beats static performance because it downclocks during genuine io waits. No governor is universally best — corroborating cpugov's experimental status. The measurement also shows the spread between best and worst governor is 15 percent even in friendly workloads.
