# Wave: entry 1543 (2026-12-24)

## 1543. irqbalance is volatile versus manual affinity and large nic queues add up to 30ms latency without throughput benefit — linux forwarding measurement — https://doi.org/10.1145/3230718.3230726
- Grade: A- (systematic Bayesian factor analysis)
- Bucket: networking. Network-tuning defaults measured: irqbalance produces volatile packet-forwarding versus stable manual affinity, larger queue sizes add up to 30ms latency with zero throughput gain, and both receive packet steering and low rx-usecs can induce receive livelock. Network kernel defaults embed interactive-use assumptions that hurt throughput serving — and the knobs have pathological regions, not monotonic improvement.
