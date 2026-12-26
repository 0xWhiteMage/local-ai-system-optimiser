# Wave: entry 3399 (2026-12-26)

## 3399. high operating frequencies reduce prefill latency but their positive impact on memory-bound decode latency is capped by external memory bandwidth — simulation-validated analysis — https://arxiv.org/abs/2512.22066

- Grade: B+ (validated simulation analysis)
- Bucket: decode-physics. The frequency ceiling formalized at the architecture level: decode gains from compute clocks stop exactly where memory bandwidth saturates — beyond that clocks only buy idle waiting. Optimal energy-delay configuration varies by phase. Replicates the cycle-count-rises-with-frequency mechanism from the hardware-design direction.
