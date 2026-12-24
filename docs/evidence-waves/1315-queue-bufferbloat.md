# Wave: entry 1315 (2026-12-24)

## 1315. host packet-queue bufferbloat: 4096-packet queues add 30-60ms to median rtt — queue length proportional latency — linux forwarding measurement — https://doi.org/10.1145/3230718.3230726
- Grade: A (peer-reviewed, full factorial measurement design)
- Bucket: network-tuning. Bufferbloat quantified in host networking: RTT increases proportional to packets-in-system — 4096-packet queues add 30-60ms to median RTT, worse at tail percentiles. Long queues are latency poison for packet-processing-heavy machines: distributed inference hosts inherit the same queueing dynamics on their interconnect paths.
