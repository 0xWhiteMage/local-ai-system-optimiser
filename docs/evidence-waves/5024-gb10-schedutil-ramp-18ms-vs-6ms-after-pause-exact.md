# Wave: entry 5024 (2026-12-26)

## 5024. gb10 schedutil makes fixed work after a 10ms pause take 18.2ms instead of 6.4ms on slow cores and 11.2 instead of 4.9 on fast cores because frequency ramps too slowly — measurement — https://forums.developer.nvidia.com/t/new-dgx-spark-fans-barely-speed-up-at-high-temps-and-cant-be-adjusted-critical-please-open-fan-control/386805/8

- Grade: B+ (controlled measurement on target hardware)
- Bucket: gb10. The schedutil ramp cost replicated on gb10: bursty workloads pay 2-3x from ramp latency making governor choice significant for interactive inference — direct replication. cpugov evidence.
