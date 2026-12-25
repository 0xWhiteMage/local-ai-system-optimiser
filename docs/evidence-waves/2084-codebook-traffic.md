# Wave: entry 2084 (2026-12-25)

## 2084. extreme quantization codebooks inflate memory traffic: iq1 and iq2 quants show 60+ percent buffer-load utilization — the dequant metadata itself becomes bandwidth cost — apple silicon profiling — https://arxiv.org/html/2508.08531v1
- Grade: A- (hardware-profiling measurement)
- Bucket: quantization. The mechanism behind sub-byte non-monotonicity measured: below 4 bits the codebook lookups generate their own cache misses and buffer traffic — the compressed representation costs bandwidth to decompress. Bandwidth saved on weights is partially repaid in metadata. The quant optimum is where weight bytes and dequant traffic balance — hardware-dependent because cache sizes differ.
