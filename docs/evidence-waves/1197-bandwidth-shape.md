# Wave: entry 1197 (2026-12-24)

## 1197. strix halo stream bandwidth shape-dependent: 245.5 gb/s achievable (96 percent theoretical) but worst shapes get only 71 — crucible calibration — https://github.com/jaedync/crucible-strix-halo/blob/main/docs/CALIBRATION.md
- Grade: B+ (controlled 601-shape sweep on identical hardware)
- Bucket: bandwidth-methodology. The "215 GB/s real" community figure is wrong: well-shaped streams sustain 245.5 GB/s (96% of 256 theoretical) on the same hardware — but the worst access shape achieves only 71 GB/s. Single small transfers are launch-latency dominated (256 KiB at 42 GB/s versus 2 GiB at 244 GB/s). Bandwidth is not a number but a distribution over access shapes — and the MALL cache cliff sits at 48 MiB.
