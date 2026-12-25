# Wave: entry 1976 (2026-12-25)

## 1976. non-gpu components account for 20-25 percent of system power in inference serving: gpu power is not system power — energy breakdown measurement — https://doi.org/10.1145/3757892.3757900
- Grade: A- (systematic energy measurement)
- Bucket: energy. Power accounting correction: a fifth to a quarter of system power is outside gpu+cpu+dram entirely — motherboard, storage, fans, conversion losses. Optimization focusing only on the gpu misses a quarter of the bill. Per-token energy comparisons across hardware must use wall/system power or they overstate the gpu-dominated share. Consistent with the apple package-versus-wall divergence evidence.
