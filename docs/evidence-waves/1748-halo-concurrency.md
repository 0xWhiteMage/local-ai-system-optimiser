# Wave: entry 1748 (2026-12-24)

## 1748. strix halo concurrency scaling measured: 1 request 23.4 tok/s versus 16 concurrent 105.7 aggregate on qwen moe with 262k context and ttm-configured memory — production setup measurement — https://github.com/dashaun/amd-halo-vllm-rocm
- Grade: B+ (operator measurement, full-stack documented)
- Bucket: amd-unified-memory. Unified-memory concurrency economics on AMD: 4.5x aggregate throughput at 16 concurrent versus single-stream — memory bandwidth that saturates one stream still has headroom for parallel ones because MoE activation is sparse per token. The TTM-configured memory ceiling is a ceiling-not-reservation (costs nothing at idle) — operator-validating the amdmem design decision independently.
