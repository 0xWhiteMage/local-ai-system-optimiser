# Wave: entry 3781 (2026-12-26)

## 3781. amd pstate mode interactions are complex: guided mode produces best tail latency while schedutil sometimes beats the performance governor contradicting naming expectations — measurement — https://community.frame.work/t/responded-linux-amd-pstate-scaling-driver-benchmarks/45830

- Grade: C+ (controlled measurement)
- Bucket: cpugov. Additional evidence that governor selection defies intuition: passive plus schedutil measured 7 percent worse mean frame times while guided mode achieves best tails through minimum-performance-floor behavior — driver modes interact with governors in ways labels do not describe. No configuration is predictable from documentation alone. Experimental cpugov placement confirmed correct.
