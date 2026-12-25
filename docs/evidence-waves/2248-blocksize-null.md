# Wave: entry 2248 (2026-12-25)

## 2248. kv block size barely affects performance when memory is unconstrained: 16 vs 128 blocks near-identical throughput — fragmentation differences only matter at capacity — measured — https://github.com/vllm-project/vllm/issues/6868
- Grade: B+ (measured comparison)
- Bucket: serving-config. The block-size tuning question answered conditionally: it's a memory-efficiency parameter, not a speed parameter — invisible until memory pressure binds. Another example of configuration that matters only at the constraint — tuning invisible in unconstrainted testing. Validates the measurement-at-operating-point principle.
