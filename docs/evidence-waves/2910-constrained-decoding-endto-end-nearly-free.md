# Wave: entry 2910 (2026-12-26)

## 2910. end-to-end json throughput with constrained decoding is nearly unchanged versus unconstrained: per-object rate 18.16 without versus 17.72-18.02 with xgrammar or formatron — constraint cost invisible at the right measurement level — measurement — https://arxiv.org/abs/2506.01151

- Grade: B+ (measurement)
- Bucket: serving. The measurement-level lesson: per-step overhead measurements suggested constraint decoding was expensive, but per-object end-to-end rates show it nearly free — because constrained generation produces valid output without retries. Which level you measure changes the conclusion. The metrics hierarchy matters: end-to-end outcomes absorb per-step costs that look scary in isolation.
