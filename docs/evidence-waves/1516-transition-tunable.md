# Wave: entry 1516 (2026-12-24)

## 1516. amd pstate transition-delay is a tunable kernel parameter with measurable energy-performance tradeoffs: 600us chosen as the balance point — kernel development measurement — https://lkml.indiana.edu/hypermail/linux/kernel/2405.1/03771.html
- Grade: B+ (kernel-developer controlled measurements)
- Bucket: frequency-scaling. Even the frequency-transition delay itself is tuned with real consequences: amd-pstate's 600us versus 1000us choice shifts energy 5-22% and throughput measurably across client counts. Kernel frequency-control parameters are performance-relevant at percent scale — and they're chosen as compromises, not optima.
