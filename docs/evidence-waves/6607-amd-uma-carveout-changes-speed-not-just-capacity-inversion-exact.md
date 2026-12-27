# Wave: entry 6607 (2026-12-26)

## 6607. controlled measurement finds larger uma carveouts decoding 1.4 to 3.0x faster on the igpu while simultaneously slowing cpu inference by reducing host memory with rocm unified memory requiring the small carveout for oversized models making the carveout a speed trade not a pure gain — controlled measurement — https://github.com/JHKNcz/igpu-llm-bench/blob/main/FINDINGS.md

- Grade: B+ (controlled measurement)
- Bucket: amdmem evidence: carveout size trades cpu memory against gpu speed making the optimal setting model and backend dependent not maximal — amdmem evidence.
