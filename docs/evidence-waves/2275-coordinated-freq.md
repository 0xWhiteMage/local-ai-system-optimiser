# Wave: entry 2275 (2026-12-25)

## 2275. coordinated cpu-gpu frequency control beats either alone: neither resource idle — throughput 6.4 vs 5.3-5.9 images per second — measurement — https://dl.acm.org/doi/full/10.1145/3754598.3754670
- Grade: B+ (controlled measurement)
- Bucket: power. The pipeline-balance principle quantified: optimizing one side of a cpu-gpu pipeline starves the other — the bottleneck migrates rather than disappearing. Power/frequency tuning must be coordinated across the pipeline. Directly relevant to unified-memory systems where cpu preprocessing and gpu inference share bandwidth: tuning one side in isolation is structurally wrong.
