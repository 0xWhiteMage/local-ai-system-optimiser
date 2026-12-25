# Wave: entry 2515 (2026-12-25)

## 2515. tensor parallel reduces inter token latency to 0.52-0.73x baseline across 13 checkpoints on spark clusters: dense models benefit most — architecture dependent — controlled measurement — https://arxiv.org/html/2611.20289
- Grade: A- (controlled measurement)
- Bucket: gb10-cluster. The tp benefit on spark clusters quantified per architecture: decode acceleration real but model-dependent — dense approaches theoretical, moe less. Cluster inference value depends on what you serve. Nuances the tp-helps-decode evidence: benefits are architecture-conditional, measured at 0.52-0.73x itl.
