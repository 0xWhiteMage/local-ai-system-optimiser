# Wave: entry 3244 (2026-12-26)

## 3244. on strix halo cpu inference threads starve the gpu within one shared power budget: default worker counts drop gpu clocks from 2.8 to 1.77ghz costing 30 percent decode — measurement — https://github.com/Niko1221/Strata/issues/2711

- Grade: C+ (controlled single-system measurement)
- Bucket: amd-platform. The unified power budget contention documented with sensor data: cpu-gpu power sharing means host compute directly taxes accelerator clocks — cpu thread count is a gpu performance variable. Validates system quietness on unified-power hardware with the mechanism nailed: the budget is zero-sum across compute domains. Explains divergent strix halo measurements by engine thread configuration.
