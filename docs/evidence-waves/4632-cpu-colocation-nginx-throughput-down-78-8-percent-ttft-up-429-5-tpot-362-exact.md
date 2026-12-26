# Wave: entry 4632 (2026-12-26)

## 4632. unprotected cpu co-location with nginx reduces llm serving throughput by 78.8 percent increases ttft by 429.5 percent and tpot by 362.4 percent not through slower gpu kernels but amplified cpu-side stage tails — measurement — https://arxiv.org/html/2609.05425v1

- Grade: A- (controlled measurement, systematic)
- Bucket: serving. The host-cpu interference quantified: co-located workloads destroy serving through dispatch-path stalls not gpu competition making cpu quietness a serving-critical resource — 78 percent throughput loss. cpu-side not gpu. Quietness critical.
