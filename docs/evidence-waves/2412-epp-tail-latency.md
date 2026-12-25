# Wave: entry 2412 (2026-12-25)

## 2412. epp power saving settings increase p99 tail latency particularly under heavy load on inference servers: measured on triton inference server — the qos violation mechanism quantified — peer-reviewed — https://dl.acm.org/doi/full/10.1145/3797905.3800518
- Grade: A (peer-reviewed, inference workload)
- Bucket: cpu-frequency. Direct evidence on inference serving: energy-performance preference biased toward savings measurably violates latency qos under load — the tradeoff is load-dependent, advantageous only at low load. cpugov's premise validated at peer-review grade on the exact workload class. Governor choice is a serving-configuration decision with measured tail-latency consequences.
