# Wave: entry 1423 (2026-12-24)

## 1423. moe decode is host-bound: gpu idle fraction stays 73-81 percent even at batch 16 while dense drops below 5 — kernel fragmentation measured — https://arxiv.org/html/2603.12465
- Grade: A- (systematic overhead decomposition)
- Bucket: moe-serving. Why MoE serving taxes persist: GPU idle fractions measured directly — dense-model idle collapses below 5% at moderate batch as kernel launches amortize, but MoE stays 73-81% idle even at batch 16 because expert routing fragments execution into many small kernels separated by host-side dispatch. MoE decode is orchestration-bound not hardware-bound: the CPU dispatch path is the bottleneck, explaining why the tax resists batching.
