# Wave: entry 2147 (2026-12-25)

## 2147. frequency inversion in the linux scheduler: cores take dozens to hundreds of milliseconds to reach high frequency — placing threads on cold cores wastes the ramp — fixing placement improves 23 of 60 applications up to 56 percent — atc measurement — https://files.usenix.org/s3fs-public/cdn/atc20-gouicem.pdf
- Grade: A (peer-reviewed measurement across 60 applications)
- Bucket: cpu-power. The governor problem is deeper than governor choice: even with correct frequencies, the scheduler defeats them by placing threads on cold cores. Frequency ramp latency means bursty workloads run at low frequency regardless of policy. The cpu-side latency of inference is partly a scheduler-placement artifact — explains why pinning inference processes to consistently-warm cores helps beyond affinity effects.
