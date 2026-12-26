# Wave: entry 5022 (2026-12-26)

## 5022. gb10 acpi lpi table claims idle exit takes 42-433 microseconds but real wake takes 300us or more for every state making cpuidle park cores too deep on wrong vendor data — measurement — https://forums.developer.nvidia.com/t/new-dgx-spark-fans-barely-speed-up-at-high-temps-and-cant-be-adjusted-critical-please-open-fan-control/386805/8

- Grade: B+ (controlled measurement on target hardware)
- Bucket: gb10. The firmware lie exact: vendor lpi tables misreport wake latency by up to 7x making cpuidle suboptimally aggressive on gb10 — vendor data wrong. cstates evidence hardened.
