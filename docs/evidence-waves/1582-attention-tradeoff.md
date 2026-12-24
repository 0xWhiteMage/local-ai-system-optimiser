# Wave: entry 1582 (2026-12-24)

## 1582. attention variant design is a compute-memory tradeoff surface: mla variants explicitly exchange additional computation for reduced memory accesses — hardware-centric analysis — https://arxiv.org/html/2506.02523v1
- Grade: A- (systematic hardware analysis)
- Bucket: attention-mechanics. Attention architecture IS memory-system engineering: MLA variants trade recomputation for smaller cache footprints because memory access is the scarce resource. Operational intensity per variant crosses roofline ridges differently across sequence lengths — the best attention variant depends on context length and hardware ridge point. Architecture selection is an operating-point function even within one model family.
