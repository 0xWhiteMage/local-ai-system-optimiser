# Wave: entry 2814 (2026-12-26)

## 2814. preemptbench: replacing online length predictor with privileged statistical oracle yields no significant gain over lifo — the oracle summarizes the distribution not the realization — measurement — https://aclanthology.org/2026.emnlp-industry.145.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The length-prediction ceiling demonstrated negatively: even perfect population-level length knowledge does not beat simple lifo preemption, because per-request realization variance dominates — the memoryless evidence replicated inside scheduling. Scheduling sophistication has a hard ceiling set by intrinsic unpredictability: investment in prediction machinery buys nothing beyond simple heuristics in the low-breach regime.
