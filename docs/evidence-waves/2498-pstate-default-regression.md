# Wave: entry 2498 (2026-12-25)

## 2498. mariadb regression at kernel 6.12 coincides with amd pstate powersave default transition: the kernel governor default change caused measurable database regression — controlled longitudinal measurement — https://www.phoronix.com/review/linux-510-linux-74
- Grade: B+ (controlled longitudinal measurement)
- Bucket: cpu-frequency. The kernel-default governor regression replicated on a second workload: the powersave default cost measurable database throughput — direct real-world harm from the exact transition documented earlier. cpugov's premise has now been validated on databases, inference serving, and controlled microbenchmarks. Governor selection matters at the distribution-default level, not just for tuned systems.
