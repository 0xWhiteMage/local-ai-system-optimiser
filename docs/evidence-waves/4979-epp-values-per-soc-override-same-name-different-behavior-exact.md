# Wave: entry 4979 (2026-12-26)

## 4979. amd epp preference names map to different numeric values per soc with per-cpu-type overrides making identical epp settings mean different behavior across platforms — kernel source — https://github.com/torvalds/linux/blob/master/drivers/cpufreq/amd-pstate.c

- Grade: A (kernel source)
- Bucket: linux-power. The epp semantics instability: the same energy performance preference name produces different hardware hints on different socs making cppcepp tuning non-portable — platform-dependent. experimental validated.
