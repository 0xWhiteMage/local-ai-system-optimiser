# Wave: entry 2068 (2026-12-25)

## 2068. swappiness is an io-cost ratio not a swap-eagerness dial: values above 100 correct when swap is faster than filesystem — kernel vendor documentation — https://docs.kernel.org/admin-guide/sysctl/vm.html
- Grade: A (kernel vendor documentation)
- Bucket: memory-reclaim. The semantic correction now vendor-documented: swappiness expresses relative io cost — high values are correct for fast swap (zram), low values express expensive swap. The universal low-swappiness advice inverts the mechanism. Also documented: the optimal value is workload-dependent even in the kernel's own words. Vendor-grade support for the read-only advisory posture — there is no correct static value to automate.
