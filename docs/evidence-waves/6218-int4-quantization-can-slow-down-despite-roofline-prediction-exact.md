# Wave: entry 6218 (2026-12-26)

## 6218. measured analysis finds weight only int4 slowing down memory bound attention projections despite roofline predicting 3.9x speedup because dequantization overhead dominates making quantization benefit model dependent — measured analysis — https://robertzhang.me/mla-profiling/paper.pdf

- Grade: B+ (measured analysis)
- Bucket: measurement-evidence. Quantization honest negative: int4 can slow memory bound kernels despite bandwidth predictions making quantization benefit not roofline predictable — quantization evidence cautionary.
