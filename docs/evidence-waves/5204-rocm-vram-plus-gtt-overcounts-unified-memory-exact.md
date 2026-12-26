# Wave: entry 5204 (2026-12-26)

## 5204. rocm tools sum vram and gtt reporting 132gb on strix halo but both pools are the same physical memory with different allocation semantics making available memory overcounted — upstream issue — https://github.com/ROCm/ROCm/issues/6004

- Grade: B+ (upstream documented)
- Bucket: amd. The memory accounting trap: apu memory reporting double counts unified memory making capacity planning wrong by 2x — validated. direct amdmem detection relevance.
