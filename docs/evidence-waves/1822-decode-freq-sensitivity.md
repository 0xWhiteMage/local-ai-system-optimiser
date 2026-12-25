# Wave: entry 1822 (2026-12-25)

## 1822. decode frequency sensitivity quantified: 50 percent gpu frequency reduction increases per-token latency less than 20 percent, while prefill ttft rises 8-12 percent per 10 percent frequency cut — ecoinfer phase-aware measurement — https://www.mdpi.com/2079-9292/15/10/2139
- Grade: A- (controlled measurement, published)
- Bucket: gpu-power. The phase asymmetry in precise numbers: decode tolerates deep frequency cuts because hbm bandwidth is the critical path, prefill pays almost linearly. Energy has a sweet spot at neither extreme — the nonlinear tradeoff means both max-frequency and min-frequency waste energy. Cross-confirms the gb10 knee measurements on different hardware with a formal energy model: the cap choice is phase-mix-dependent, and decode-heavy serving can cut deeper.
