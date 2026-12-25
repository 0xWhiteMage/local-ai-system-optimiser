# Wave: entry 1910 (2026-12-25)

## 1910. speculative decoding inversion by batch size confirmed at production scale: spec-3 gains 22-49 percent across concurrency but spec-5 degrades at high concurrency — verification cost grows compute-bound — paypal production measurement — https://arxiv.org/abs/2604.19767
- Grade: A- (production deployment measurement, 40 configurations)
- Bucket: model-runtime. Production-quantified sd operating window: the technique trades idle compute for throughput, so its value is a batch-size function — at high concurrency the system is compute-bound and rejected-token verification is pure cost. Aggressive speculation (5 tokens) is counterproductive under load. The optimum speculation depth is a concurrency function — yet another no-universal-configuration result, and a warning against max-speculation defaults.
