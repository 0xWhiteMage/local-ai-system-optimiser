# Wave: entry 1954 (2026-12-25)

## 1954. amd vendor documents amd-pstate-epp semantics: powersave does not lock minimum frequency — hardware selects frequency biased by epp, performance governor for hpc — vendor tuning guide — https://docs.amd.com/api/khub/documents/dmYspIYnfq3hd3wjwSMJmw/content
- Grade: A+ (vendor documentation)
- Bucket: cpu-frequency. The vendor reference for the cppcepp target's mechanism: epp is a bias hint not a frequency lock, and powersave-under-epp still ramps with load — semantics completely different from intel-era powersave. This is why governor advice cannot transfer across driver generations: the same governor name means different things on acpi-cpufreq, amd-pstate, and amd-pstate-epp. Vendor-documented mechanism evidence for the target's per-cpu epp controls and the measurement-guided posture.
