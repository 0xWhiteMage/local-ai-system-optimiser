# Wave: entry 4107 (2026-12-26)

## 4107. improved zswap shrinker protection reduces swapins 64.12 percent translating to 10.32 percent faster kernel builds: zswap eviction quality directly determines application performance — measurement — https://patchew.org/linux/20240725232813.2260665-1-nphamcs@gmail.com/

- Grade: B+ (kernel patch measurement)
- Bucket: linux-memory. The zswap quality leverage quantified: better warm page protection in zswap eliminates most unnecessary swapins making compressed-memory eviction policy a direct application performance variable — zswap effectiveness is policy-determined. Swapin reduction is speed. Zswap quality is eviction quality.
