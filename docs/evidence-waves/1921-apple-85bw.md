# Wave: entry 1921 (2026-12-25)

## 1921. apple silicon decode utilizes 85 percent of theoretical memory bandwidth: the output head alone hits 471gb/s reads — decode really is bandwidth-bound on uma, quantization reduces bytes-moved proportionally — profiling study — https://arxiv.org/pdf/2508.08531
- Grade: A- (systematic profiling)
- Bucket: apple-silicon. The bandwidth-decode model confirmed at the component level on apple: 85% of peak bandwidth utilization in decode means little headroom exists for anything else — including os housekeeping sharing the same memory. Quantization speeds decode exactly proportional to bytes reduced because bandwidth is the binding constraint. Validates the unified-memory contention advisories: any background memory traffic during decode directly costs tokens.
