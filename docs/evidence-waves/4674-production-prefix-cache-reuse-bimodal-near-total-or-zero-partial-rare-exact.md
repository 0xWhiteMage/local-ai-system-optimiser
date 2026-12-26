# Wave: entry 4674 (2026-12-26)

## 4674. production prefix cache reuse is strongly bimodal with most requests seeing either near-total or near-zero reuse and partial hits rare because multi-turn sessions either inherit context or start fresh — production measurement — https://arxiv.org/abs/2608.13573

- Grade: A- (production measurement, 2 months)
- Bucket: serving. The prefix cache benefit distribution: reuse is binary per request not fractional making cache hit rate alone a misleading benefit metric — bimodal not graded. session-structured. metric caution.
