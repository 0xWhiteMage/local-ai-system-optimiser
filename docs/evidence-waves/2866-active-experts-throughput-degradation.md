# Wave: entry 2866 (2026-12-26)

## 2866. active expert count scaling reveals consistent throughput degradation from 1 to 8 across all configurations: routing and communication overhead overshadow computational gains — moe-inference-bench measurement — https://arxiv.org/html/2508.17467

- Grade: A- (peer-reviewed measurement)
- Bucket: serving-moe. The active-expert knob measured: more active experts means strictly worse throughput — the quality-capacity trade is direct. Total expert count scaling is non-linear and dimension-dependent, sometimes positive, never simple. Moe serving configuration is a three-way interaction of total experts, active experts, and ffn width — single-parameter tuning advice is always incomplete.
