# Wave: entry 1912 (2026-12-25)

## 1912. kv offload critical ratio formalized: prefill becomes pcie-bound when cached-to-prefill token ratio exceeds a hardware-computable threshold — transfer time dominates regardless of overlap — bottleneck analysis — https://arxiv.org/abs/2601.19910
- Grade: A- (analytical model with measurements)
- Bucket: kv-cache. The offload decision made computable: the critical ratio is model arithmetic intensity times pcie-bandwidth-to-compute ratio — for most realistic requests transfer time dominates so overlap barely matters. Whether kv offload helps a given workload is derivable before measuring, and the derivation depends on hardware parameters the os can enumerate. Rare example of a tuning decision that is computable rather than empirical.
