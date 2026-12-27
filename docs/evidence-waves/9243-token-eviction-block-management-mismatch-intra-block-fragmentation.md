# Wave: entry 9243 (2026-12-26)

## 9243. PagedAttention uses fixed-size blocks but KV eviction operates at token granularity — the mismatch causes intra-block fragmentation leaving a large fraction of allocated KV memory unreclaimable; token-level virtualization with asynchronous repacking recovers it while preserving CUDA Graph compatibility. https://arxiv.org/abs/2608.13263

- Grade: A-
- Bucket: memory-hierarchy
