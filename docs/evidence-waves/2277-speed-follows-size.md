# Wave: entry 2277 (2026-12-25)

## 2277. generation speed follows file size with family-dependent error of plus-minus 10-15 percent: quantizing q4 to q6 recovers consistent 2.5-3.2 accuracy points — igpu measurement — https://doi.org/10.5281/zenodo.22855665
- Grade: B+ (systematic measurement)
- Bucket: quantization. The bandwidth-model of decode speed validated simply: bytes-per-token determines speed regardless of quant scheme details — consistent with decode being memory-read-bound. The accuracy recovery per bit is quantified consistently across families. Practical selection rule: choose the largest quant that fits your memory budget at acceptable speed, quality follows bit width predictably.
