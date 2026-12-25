# Wave: entry 2094 (2026-12-25)

## 2094. minor page faults cost up to 29 percent of application execution time: lazy allocation is not free — overhead grows with memory footprint — workload measurement — https://dl.acm.org/doi/full/10.1145/3547142
- Grade: A (peer-reviewed measurement)
- Bucket: memory-management. The hidden tax on mmap-style inference: lazy allocation means paying thousands of cycles per page at first touch, spread through runtime. For inference engines mmapping multi-gb weight files, fault-in cost is substantial and scales with model size — part of why load time is slow and why populate/directio alternatives measure faster. The kernel's convenient default is the expensive one.
