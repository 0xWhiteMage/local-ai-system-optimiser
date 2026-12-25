# Wave: entry 2038 (2026-12-25)

## 2038. sub-byte quantization latency is non-monotonic: iq2_m nearly as slow as q6_k because dequantization cost dominates below 4 bit — apple silicon profiling — https://arxiv.org/html/2508.08531
- Grade: A- (systematic profiling)
- Bucket: quantization. The quant-smaller-is-faster assumption refuted with mechanism: below 4-bit the dequantization compute cost eats the bandwidth saving — the optimum is a compute-bandwidth balance point, not a monotonic shrink. Also architecture-dependent: deepseek's 2-bit is slowest while 4-bit iq4_nl at 1.73x the size runs 1.21x faster. Confirms quant selection is per-architecture measurement, now replicated across apple silicon, x86, and arm evidence in the ledger.
