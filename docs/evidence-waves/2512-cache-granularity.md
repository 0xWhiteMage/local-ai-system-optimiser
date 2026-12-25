# Wave: entry 2512 (2026-12-25)

## 2512. prefix cache granularity differs across engines: vllm block level 16 token versus sglang token level radix — reuse recognition quality differs architecturally — controlled analysis — https://arxiv.org/abs/2611.05991
- Grade: B+ (controlled analysis)
- Bucket: serving-config. The cache-granularity mechanism behind engine differences: block-level hashing misses partial-block prefixes that radix trees recover. Engine prefix-cache effectiveness is architectural, not just policy. Explains part of the engine-ranking-reordering evidence: multi-turn performance differences are granularity artifacts.
