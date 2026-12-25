# Wave: entry 2082 (2026-12-25)

## 2082. frequency inversion documented in kernel compilation: scheduler places work on cold cores requiring hundreds of milliseconds to ramp while hot cores idle — repeated inversion compounding — atc measurement — https://files.usenix.org/s3fs-public/cdn/atc20-gouicem.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: cpu-topology. The mechanism replicated in a realistic workload: even sustained parallel workloads suffer repeated inversion because the scheduler cannot see frequency state. Frequency ramp latency is the hidden constant in all bursty cpu performance — hundred-millisecond scale, matching the ttft impact measured in serving. The cpu-frequency question is not just what frequency but how fast you reach it.
