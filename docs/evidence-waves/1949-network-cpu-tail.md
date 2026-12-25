# Wave: entry 1949 (2026-12-25)

## 1949. linux network tail latency dominated by cpu management not packet processing: scheduler misattribution and interrupt tuning under unpredictable arrivals — addressing improves tail 5.3x — sigcomm root-cause analysis — https://www.cs.virginia.edu/~ktq4vj/files/SIGCOMM_Understand_Latency.pdf
- Grade: A (peer-reviewed root-cause analysis)
- Bucket: network. The network-tail root cause inverted: it's not the network stack's packet processing but how the host schedules cpu for networking — misattributed irq time and cpu-fairness abstractions. Interrupt coalescing alone delays tail requests 180us. For streaming inference apis: token delivery latency is partly a cpu-scheduling artifact, connecting the network evidence to the scheduler evidence. Tuning irq without understanding arrival patterns is ineffective.
