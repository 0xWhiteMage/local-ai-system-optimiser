# Wave: entry 3053 (2026-12-26)

## 3053. optimal speculative decoding uses a draft model 10-20x smaller than target with 3-5 draft tokens: both parameters have turning points beyond which speculation costs more than it saves — theoretical and empirical measurement — https://aclanthology.org/2024.lrec-main.725.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The speculation operating point quantified: the acceptance-cost tradeoff has an interior optimum, not a monotonic one — bigger drafts cost latency, longer drafts waste verification. Explains why speculative configurations disappoint when copied across setups: the optimum depends on the model pair. Speculative decoding is a per-model-pair tuning problem.
