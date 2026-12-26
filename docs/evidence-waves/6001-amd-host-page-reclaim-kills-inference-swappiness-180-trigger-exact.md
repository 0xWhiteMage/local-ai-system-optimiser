# Wave: entry 6001 (2026-12-26)

## 6001. replicated multi gpu report documents nine inference engine deaths in one day during long context work under memory reclaim with hsa userptr disabled stopping them completely and the trigger being a default vm swappiness 180 zram setup making aggressive swap configuration a direct gpu inference stability hazard on amd — replicated multi system report — https://github.com/Niko1221/Strata/issues/1705

- Grade: B+ (replicated multi-system report)
- Bucket: amd-evidence. Zram swappiness hazard now gpu direct: swappiness 180 reclaim kills amd inference engines making aggressive memory reclaim a serving stability issue not just throughput — read only zram posture validated again.
