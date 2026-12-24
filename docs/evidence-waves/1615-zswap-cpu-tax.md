# Wave: entry 1615 (2026-12-24)

## 1615. zswap compression work itself shows up as interval slowdown: 13-23 percent for scattered layouts during reclaim windows even in the benign cold phase — reclaim study detail — https://arxiv.org/abs/2612.02176
- Grade: B+ (systematic measurement detail)
- Bucket: memory-management. Even the benign phase of compressed reclaim is not free: compression work during reclaim windows costs 4-23% interval slowdown depending on object layout — scattered hotness forces more compression work per reclaimed byte. Object placement determines reclaim cost, which applications do not control. Compressed memory tiers trade continuous CPU tax for capacity: the tax is layout-dependent and invisible in steady-state measurement.
