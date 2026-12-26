# Wave: entry 3905 (2026-12-26)

## 3905. systematically eliminating os interference factors takes memcached p99.9 from 5ms to 32us — a 150x tail improvement at identical utilization: tail latency is systems-made not load-made — measurement — https://dl.acm.org/doi/10.1145/2670979.2670988

- Grade: A (socc measurement)
- Bucket: linux-cpu. The classic tail-latency decomposition: background processes scheduling reordering interrupt routing power saving and numa effects each contribute to tails — the gap between naive and tuned deployments is 150x. Tail latency is an operating-system artifact mostly. System quietness is latency performance.
