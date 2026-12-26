# Wave: entry 3592 (2026-12-26)

## 3592. kv cache reuse speedup is noticeable for short outputs but almost vanishes for long outputs because decode time dominates: prefix caching benefit is inversely proportional to output length — measurement — https://arxiv.org/abs/2312.07104

- Grade: B+ (production deployment measurement)
- Bucket: kv-cache. The cache-benefit shape documented in production: first-token latency reduction matters less as decode share grows — caching is a prefill optimization in a decode-dominated world. Production hit rates 52-74 percent yet end-to-end speedup concentrates in short-output traffic. Cache investments must be sized against output length distribution.
