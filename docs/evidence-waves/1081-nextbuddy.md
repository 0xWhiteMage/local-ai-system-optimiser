# Wave: entry 1081 (2026-12-24)

## 1081. linux 6.19 NEXT_BUDDY scheduler regression and late disablement — phoronix — https://www.phoronix.com/review/linux-619-next-buddy
- Grade: A- (reproducible multi-system benchmarking, git-bisected)
- Bucket: kernel-versions. The NEXT_BUDDY scheduler feature merged for Linux 6.19 regressed MySQL, SPECjbb and DayTrader measurably and was disabled in rc7 after bisection — kernel-version sensitivity is not only about missing improvements: new scheduler features can regress throughput workloads within a single release cycle.
