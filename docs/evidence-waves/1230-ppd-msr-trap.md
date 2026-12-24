# Wave: entry 1230 (2026-12-24)

## 1230. power-profiles-daemon hidden-degradation trap: sysfs reports performance yet tokens run 20-30 percent slower varying boot-to-boot; msr-level throttling invisible — documented production trap — https://carteakey.dev/blog/local-inference/local-llm-optimization/
- Grade: B (documented reproducible production trap with remediation)
- Bucket: power-profiles. An insidious degradation mode documented: power-profiles-daemon can leave Intel HWP in a degraded state where every sysfs check (scaling_governor, energy_performance_preference, cpuinfo) reports performance — yet token generation runs 20-30% slower, varying boot-to-boot, because throttling happens at the MSR level sysfs never reads. Replacing ppd with tuned-ppd made throughput rock-solid. Governor verification via sysfs is insufficient evidence of actual frequency behavior.
