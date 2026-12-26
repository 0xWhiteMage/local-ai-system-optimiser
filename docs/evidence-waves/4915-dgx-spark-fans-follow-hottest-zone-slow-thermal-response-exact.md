# Wave: entry 4915 (2026-12-26)

## 4915. dgx spark fans follow the hottest thermal zone not the load stepping up only 500rpm at 80c leaving gpu steady-state at 84c with fans near idle until threshold — controlled measurement — https://forums.developer.nvidia.com/t/new-dgx-spark-fans-barely-speed-up-at-high-temps-and-cant-be-adjusted-critical-please-open-fan-control/386805/8

- Grade: C+ (controlled user measurement, sensor logs)
- Bucket: gb10. The thermal management lag: fan control reacts to zone temperature thresholds not power making sustained gpu load under-cooled by default — reactive. slow. workload heat accumulates.
