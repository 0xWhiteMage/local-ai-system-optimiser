# Wave: entry 2226 (2026-12-25)

## 2226. attention decode operational intensity stays low regardless of kv cache size for standard attention: weight matrix cost dominates cache-size-dependent cost — hardware-centric analysis — https://digital-library.theiet.org/doi/full/10.1049/ell2.70504
- Grade: A- (hardware analysis)
- Bucket: gpu-inference. Decode's memory-bound nature is structural across attention variants: operational intensity low regardless of cache size because weight reads dominate every step. Confirms the decode-bandwidth-bound canonical shape with attention-architecture nuance: cache compression helps capacity more than decode speed. Weight bytes per token are the decode floor — every architecture pays them.
