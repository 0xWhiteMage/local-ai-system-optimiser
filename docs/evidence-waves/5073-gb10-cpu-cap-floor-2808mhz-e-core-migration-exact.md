# Wave: entry 5073 (2026-12-26)

## 5073. capping p-cores below 2808mhz backfires because the scheduler migrates hot threads to e-cores making the cap floor the e-core maximum — measurement — https://forums.developer.nvidia.com/t/lets-optimize-dgx-spark/387929/5

- Grade: B+ (controlled measurement)
- Bucket: gb10. The cap floor mechanism: below e-core frequency the cap becomes harmful making correct cap bounds platform-specific — measured. implementation guidance.
