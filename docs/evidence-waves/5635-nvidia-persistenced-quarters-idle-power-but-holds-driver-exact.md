# Wave: entry 5635 (2026-12-26)

## 5635. without nvidia persistenced gpus can lock in p0 at 20 watts idle while the daemon allows settling to p8 at 5 watts but the daemon itself keeps the driver loaded raising baseline power versus full unload making persistence configuration a workload dependent idle power decision — production measurement — https://forums.unraid.net/topic/127119-enable-nvidia-persistenced-for-proper-frequency-scaling-support/

- Grade: B (production measurement)
- Bucket: idle-evidence. The persistenced tradeoff: gpu idle power depends on driver persistence configuration in both directions making there no universal idle optimum — production measured.
