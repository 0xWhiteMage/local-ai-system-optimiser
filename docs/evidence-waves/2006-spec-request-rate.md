# Wave: entry 2006 (2026-12-25)

## 2006. speculative decoding degrades above modest request rates: rate 12 kills 5-token speculation benefit, rate 16 makes 3-token harmful — goodput-based analysis — https://arxiv.org/html/2406.14066v1
- Grade: A- (controlled analysis)
- Bucket: serving-config. The load-dependent inversion quantified in request-rate terms: the crossover happens at serving-relevant rates, meaning production deployments must choose per-load. SmartSpec-style dynamic adjustment is the correct answer but engine-owned. For single-user workstations, request rate is low so speculation usually wins — matching the batch-1 evidence. The user's deployment shape decides.
