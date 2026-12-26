# Wave: entry 4934 (2026-12-26)

## 4934. enforced suspended-kv residency reduces goodput 41 percent at saturation while eviction increases resume ttft from 66-75ms to 687-705ms making the residency-eviction tradeoff exactly quantified — measurement — https://arxiv.org/html/2608.30830v1

- Grade: A- (controlled measurement, vLLM patch)
- Bucket: serving-evidence. The residency tradeoff exact: suspended kv either costs 41 percent capacity or 10x resume latency making agent-workload memory management a sharp either-or — no free lunch. quantified.
