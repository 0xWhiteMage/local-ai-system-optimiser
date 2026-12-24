# Wave: entry 1175 (2026-12-24)

## 1175. mmio nic writes: single core sustains 120 gbps; blueflame cuts small-message latency 800ns but throughput suffers — HotOS — https://sigops.org/s/conferences/hotos/2025/papers/hotos25-240.pdf
- Grade: A (peer-reviewed, measured on ConnectX-6 Dx)
- Bucket: interconnect. MMIO write path characterization: one CPU core can write 120 Gbps of packet data via MMIO — exceeding 100GbE line rate — with MMIO write latency ~217ns; BlueFlame improves small-message latency ~800ns but NVIDIA's own drivers disable it under load because peak transmission rates suffer. Another measured latency/throughput trade-off that static tuning cannot resolve universally.
