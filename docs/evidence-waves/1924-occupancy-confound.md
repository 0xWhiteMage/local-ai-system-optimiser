# Wave: entry 1924 (2026-12-25)

## 1924. gpu occupancy has two denominators differing by 5x: architectural limit versus kernel resource cap both correct but answer different questions — practitioner confusion structural — hopper dissection — https://arxiv.org/abs/2609.12923
- Grade: A- (systematic counter-level analysis)
- Bucket: measurement-methodology. Why gpu utilization arguments go in circles: 12% occupancy against the architectural limit is 95% against the kernel's actual resource cap — the kernel is saturated either way. Utilization numbers are meaningless without the normalization stated. SM utilization additionally depends on clock frequency during measurement, so fleet data violates the expected ordering. Monitoring dashboards comparing utilizations across kernels or frequencies are comparing different units.
