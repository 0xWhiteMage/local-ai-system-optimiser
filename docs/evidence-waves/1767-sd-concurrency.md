# Wave: entry 1767 (2026-12-25)

## 1767. speculative decoding benefit collapses with concurrency: spec-5 gains only at concurrency 4 or below, degrading at higher concurrency while spec-3 holds 22-49 percent — controlled sweep measurement — https://arxiv.org/html/2604.19767v1
- Grade: A- (systematic concurrency-temperature sweep)
- Bucket: speculative-decoding. Speculative decoding is a low-concurrency optimization: at high concurrency memory bandwidth saturates and extra draft compute is pure cost. Serving-flleet sd decisions must be made at production concurrency, not single-stream — single-user benchmarks systematically overstate the benefit, exactly the inversion direction that misleads homelab operators reading datacenter-oriented results.
