# Wave: entry 5475 (2026-12-26)

## 5475. amd gtt allocations are invisible to memory cgroups so the oom killer sees gpu processes as memory light and kills innocent bystanders instead with measured 50.6 gigabytes unaccounted — production measurement strix halo — https://github.com/ROCm/legacy-rocm-build/issues/6370

- Grade: B+ (production measurement, Strix Halo)
- Bucket: amd-evidence. oom-evidence. HIGH VALUE the gtt accounting hole: half the memory can be invisible to the kernel accounting making oom victim selection wrong on amd unified memory — measured production. relevant to amdmem and oom tiers.
