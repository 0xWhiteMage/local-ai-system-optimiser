# Wave: entry 2160 (2026-12-25)

## 2160. concurrent gpu plus npu inference on strix halo triggers data fabric machine-check errors and host hangs within 2-26 seconds: prevented by holding fclk — vendor-tracker evidence — https://github.com/ROCm/TheRock/issues/8709
- Grade: A- (vendor-tracker reproduction)
- Bucket: amd-platform. The dark side of fabric clocking: fclk droop isn't just slow — concurrent accelerator load with dynamic fabric clocking crashes the host entirely. Holding fclk prevents it. The power_dpm question on strix halo is stability-critical not just performance: auto is unsafe under combined gpu+npu load. Yet more evidence the amd power management defaults are wrong for inference — with correctness stakes now, not just speed.
