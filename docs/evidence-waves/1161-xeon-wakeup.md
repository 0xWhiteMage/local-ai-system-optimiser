# Wave: entry 1161 (2026-12-24)

## 1161. modern xeon wakeup latency 150-190us versus 12-21us on older generations; one-line kernel patch yields 5x reduction — phoronix/kernel patch — https://www.phoronix.com/news/5x-Wakeup-Latency-Reduce-Xeon
- Grade: A- (kernel-patch level evidence with per-platform exit-latency table)
- Bucket: idle-latency. Sapphire Rapids+ Xeons suffer ~150µs wakeup latency with the menu governor under NOHZ_FULL — versus 12-21µs on Ice Lake/Skylake — because DDR5 power management, per-tile power gating and CXL restoration make deep package C-states costly; a 25% safety-margin patch cuts wakeup 5x. Cross-vendor corroboration that idle-exit costs are RISING on modern platforms — idle-state policy matters more each generation.
