# Wave: entry 4802 (2026-12-26)

## 4802. the self-attention share of allocated kv cache ranges 27.8-54.5 percent dynamically with workload on hybrid models making static kv partitioning wrong most of the time — measurement — https://arxiv.org/abs/2503.18292

- Grade: B+ (controlled measurement)
- Bucket: serving. The allocation dynamism: kv memory demand shifts 2x between layer types within a single deployment making static allocation ratios structurally wrong — 2x dynamic range. workload-varying. dynamic required.
