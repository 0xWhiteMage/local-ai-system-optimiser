# Wave: entry 3705 (2026-12-26)

## 3705. adapter loading takes 17.5 percent of ttft in unloaded systems with pcie contention worsening as request diversity increases: many-adapter serving is bandwidth-limited by adapter transfers not compute — measurement — https://tianyin.github.io/pub/chameleon.pdf

- Grade: B+ (controlled measurement)
- Bucket: serving. The adapter-loading bottleneck documented: 500 distinct adapters saturate the pcie link with weight transfers making model diversity itself a capacity cost — the serving tax scales with the number of adapters not their size. Multi-lora economics are transfer economics. Engine-owned but shapes deployment design.
