# Wave: entry 9771 (2026-12-26)

## 9771. Deployment measurement on a production infrastructure-diagnostic workflow of 90+ steps and 70 agents processing hundreds of incidents weekly: inter-verifier agreement degrades from kappa 0.631 on coarse verdicts to 0.431 on failure-class attribution — evaluators agree on WHETHER systems fail but not WHY — and LLM extraction nondeterminism of plus-or-minus 0.10 F1 across draws is the dominant source of verifier instability, versus 0.005 for a deterministic classifier; attention failures form the majority of classified production errors, prioritizing synthesis logic over knowledge or tooling. Evaluation instruments require the same stability engineering as the systems they assess: a nondeterministic verifier cannot localize failures in a nondeterministic system, and coarse agreement statistics conceal diagnostic disagreement exactly where remediation decisions are made. https://arxiv.org/abs/2612.38007

- Grade: A
- Bucket: measurement-validity
