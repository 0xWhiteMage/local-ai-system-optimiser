# Wave: entry 1386 (2026-12-24)

## 1386. dirty-ratio denominators exclude anonymous memory: identical sysctls produce different real thresholds as workload memory mix shifts — writeback mechanism analysis — https://maxdoubin.com/writeback
- Grade: B+ (kernel mechanism analysis with measurements)
- Bucket: writeback. The writeback-threshold illusion: dirty_ratio percentages are computed against free-plus-file-backed memory, excluding anonymous — so the real threshold shrinks exactly when applications consume memory, and identical sysctls mean different things on different workload mixes. Inference machines with huge anonymous residency have far lower effective dirty thresholds than the same settings on file-serving machines.
