# Wave: entry 3617 (2026-12-26)

## 3617. dynamically reducing thread count effectively reduces memory contention for irregular-access workloads while compute-intensive scaling workloads need no reduction: moldability benefit is access-pattern-dependent — measurement — https://dl.acm.org/doi/10.1145/3731599.3767701

- Grade: A- (peer-reviewed measurement)
- Bucket: cpu-inference. The parallelism-contention tradeoff documented: more threads means more memory interference for irregular workloads so fewer threads run faster — parallelism is harmful under memory contention. The optimal thread count is access-pattern-dependent not core-count-determined. Reinforces the bandwidth-saturation thread-count predictability finding.
