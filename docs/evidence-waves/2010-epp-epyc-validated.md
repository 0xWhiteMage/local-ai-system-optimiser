# Wave: entry 2010 (2026-12-25)

## 2010. amd-pstate-epp powersave frequently yields best performance-per-watt on epyc 9005 without compromising performance: epp semantic gap confirmed across database and rendering workloads — phoronix measurement — https://www.phoronix.com/review/amd-epyc-9005-pstate/4
- Grade: B+ (systematic cross-workload measurement)
- Bucket: frequency-power. The cppcepp premise validated on server hardware: epp powersave is not frequency-capped powersave — on epyc it matches or beats acpi-cpufreq performance in several workloads while saving 20w per socket. Reinforces the mechanism evidence that epp is a hint not a lock — and why intel-and-amd governor semantics cannot be unified. The 500w tdp parts make fleet-scale savings material.
