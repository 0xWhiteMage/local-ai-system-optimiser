# Wave: entry 2904 (2026-12-26)

## 2904. linux host network stack achieves about 42gbps throughput per core exploiting all nic offload features — best case measurement — host network stack overheads paper — https://www.cs.cornell.edu/~qizhec/paper/tcp_2021.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: networking. The per-core network ceiling measured: even with every offload feature, a single core tops out around 42gbps — 100g networking is inherently multi-core, which means cpu-core allocation becomes a network-capacity decision. Numa placement of network processing is bandwidth-critical infrastructure, connecting the cpu placement evidence to the fabric evidence.
