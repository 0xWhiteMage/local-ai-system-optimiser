# Wave: entry 1542 (2026-12-24)

## 1542. gpu co-runner identity changes operator slowdown even at fixed sm allocation: interference prediction requires knowing what else runs — pairsight analysis — https://arxiv.org/abs/2610.23086
- Grade: A- (systematic operator-level characterization)
- Bucket: gpu-sharing. GPU interference is not capturable in a single number: the same kernel at the same SM allocation slows differently depending on the co-runner's identity — interference is relational, not additive. Co-location performance can't be predicted from solo profiles: the pair is the unit of analysis.
