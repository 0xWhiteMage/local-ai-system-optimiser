# Wave: entry 2938 (2026-12-26)

## 2938. rocm hip versus vulkan bandwidth gap on strix halo reported as 40 versus 58 percent of peak but reproduction measures only 6-12 percent: same workload same hardware family different gap — cross-system measurement variance — https://github.com/ggml-org/llama.cpp/issues/24438

- Grade: B+ (cross-system reproduction)
- Bucket: amd. The reproduction-shrinks-the-gap pattern again: initial report of a 1.5x backend gap reproduced at 1.06-1.12x on a second system — hardware-lottery and software-version variance inflate first reports. Validates requiring cross-system replication before promotion: single-system backend comparisons systematically overstate differences. Profiler byte counters confirmed bogus on gfx1151, so even the measurement tools are version-suspect.
