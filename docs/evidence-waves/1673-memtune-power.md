# Wave: entry 1673 (2026-12-24)

## 1673. memory tuning can cost cpu performance through the power budget: raising vsoc to stabilise fast ddr5 added 15 watts to the io die, leaving 7 percent less for cores under the package power limit — ryzen tuning measurement — https://forum.level1techs.com/t/ryzen-9950x-ram-tuning-and-benchmarks/219347
- Grade: B+ (careful operator measurement)
- Bucket: cpu-power. Memory overclocking is not free even when stable: the memory-controller voltage needed for fast DDR5 draws power counted against the same package budget as the cores, measurably reducing CPU-heavy benchmark performance. Zero-sum power budgeting means memory speed trades against compute — the optimum is workload-dependent even within firmware-owned settings, and the trade is invisible without power instrumentation.
