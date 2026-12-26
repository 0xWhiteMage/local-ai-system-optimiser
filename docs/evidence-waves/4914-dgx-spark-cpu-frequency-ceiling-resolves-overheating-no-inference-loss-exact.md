# Wave: entry 4914 (2026-12-26)

## 4914. dgx spark user-controlled test shows custom cpu frequency ceiling plus schedutil completely resolves overheating on a two-spark inference cluster without affecting inference speed — user measurement — https://forums.developer.nvidia.com/t/new-dgx-spark-fans-barely-speed-up-at-high-temps-and-cant-be-adjusted-critical-please-open-fan-control/386805/8

- Grade: C+ (user measurement, controlled, NVIDIA forums)
- Bucket: gb10. The clock ceiling thermal validation on gb10 itself: frequency capping fixes thermal overload without inference cost replicating the decode frequency-insensitivity finding on the target platform — promotion-grade replication. experimental-validated.
