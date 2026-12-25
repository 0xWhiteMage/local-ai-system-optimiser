# Wave: entry 2189 (2026-12-25)

## 2189. autonuma fails on workloads without temporal locality: most graph-analytics pages are accessed once ever — migration is pure cost — object-level tiering 21-51 percent better — characterization — https://arxiv.org/html/2212.04344
- Grade: A- (behavior-instrumented characterization)
- Bucket: numa. The autonuma design assumption exposed: migration only pays when pages are re-accessed — single-access workloads make every migration pure overhead. Streaming-style inference weight access has exactly this shape: read once per token, never again at the same address for the same purpose. More mechanism evidence for why dynamic memory-tiering correction fails inference-shaped workloads structurally.
