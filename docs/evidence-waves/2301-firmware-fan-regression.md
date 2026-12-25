# Wave: entry 2301 (2026-12-25)

## 2301. gb10 firmware update reduced fan aggressiveness: post-update thermal throttling at 96-97c acpi zones with quieter fans — reproducible regression — https://forums.developer.nvidia.com/t/dgx-spark-gb10-thermal-throttling-after-ec-uefi-updates-acpi-zones-96-97c-fans-not-ramping/377044
- Grade: B+ (documented reproducible regression)
- Bucket: gb10-hardware. Firmware is a performance variable in both directions: an ec/uefi update made thermals worse — fans ramp less, acpi zones hit cutoff, clocks drop. Documented with throttle counters. Validates the project's firmware-caution posture: firmware changes are outside scope precisely because they're uncontrolled variables, and here the vendor's own update measurably regressed sustained inference.
