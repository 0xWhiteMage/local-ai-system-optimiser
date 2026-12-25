# Wave: entry 2145 (2026-12-25)

## 2145. windows multi-gpu decode stuck at p8: each gpu busy only in bursts while waiting for peers so the driver never leaves idle state — 7-9 versus 90-110 tok/s, fixed by clock locking — engine reproduction — https://github.com/unslothai/unsloth/issues/22281
- Grade: A- (engine reproduction with mechanism)
- Bucket: gpu-power. The p8 trap mechanism generalized: any pipeline-parallel arrangement where gpus idle between bursts defeats utilization-based clock ramping — the driver never sees sustained load. Windows wddm makes it worse but the mechanism is architectural: bursty distributed inference is the enemy of dvfs. Validates clock locking for multi-gpu serving while explaining why single-gpu continuous use doesn't need it.
