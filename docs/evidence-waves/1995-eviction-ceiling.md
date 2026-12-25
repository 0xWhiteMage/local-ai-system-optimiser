# Wave: entry 1995 (2026-12-25)

## 1995. cache hit ratio near-ceiling on multi-turn traces regardless of policy: lru 91.6 versus tuned 92.3 — eviction policy only matters when locality is weak — unicache measurement — https://dl.acm.org/doi/pdf/10.1145/3805652
- Grade: A- (controlled measurement)
- Bucket: kv-cache. The counterpoint that bounds the eviction-policy value: when workload locality is strong, every reasonable policy performs near-ceiling — the 14-27 percent gaps only appear in weak-locality mixes. Eviction tuning is a marginal-workload optimization, irrelevant to single-user interactive use where recency dominates. Effort is better spent on capacity (the step-function cliff evidence) than policy.
