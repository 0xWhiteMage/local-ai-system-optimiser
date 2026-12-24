# Wave: entry 1718 (2026-12-24)

## 1718. intel thread director telemetry unreliable: hardware may fail to generate valid class ids, and classification shows orders-of-magnitude skew between classes — measured evaluations — https://doi.org/10.1145/3546591.3547532
- Grade: A- (peer-reviewed measurement)
- Bucket: hybrid-cpu. Hardware scheduling hints on hybrid Intel are themselves unreliable: invalid telemetry and degenerate classification distributions mean the OS scheduler receives noisy guidance. Reinforces the hybrid-Intel advisory pattern — the platform's automatic behaviors cannot be trusted to place inference threads correctly, which is why explicit measurement beats affinity automation.
