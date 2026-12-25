# Wave: entry 2555 (2026-12-25)

## 2555. network tuning inversion traps measured: irqbalance volatile, larger queues add up to 30ms latency without improving forwarding, low rx usecs can induce receive livelock — bayesian factor analysis — https://dl.acm.org/doi/pdf/10.1145/3230718.3230726
- Grade: A- (peer-reviewed measurement)
- Bucket: network. The network-tuning folk wisdom measured and found inverted: bigger queues cost latency without throughput benefit, aggressive interrupt coalescing reduction risks livelock, and irqbalance itself is volatile. Distribution defaults are often correct and tuning guides often wrong — replication of the no-universal-network-configuration evidence with magnitude.
