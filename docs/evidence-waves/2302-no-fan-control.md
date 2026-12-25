# Wave: entry 2302 (2026-12-25)

## 2302. gb10 fan control is not exposed to linux: nvidia-smi fan n/a, no pwm device — cooling control is firmware-owned — documentation — https://forums.developer.nvidia.com/t/dgx-spark-gb10-thermal-throttling-after-ec-uefi-updates-acpi-zones-96-97c-fans-not-ramping/377044
- Grade: A- (platform documentation)
- Bucket: gb10-hardware. The fan-control boundary confirmed: no user-accessible fan control exists on gb10 — thermal policy is entirely firmware-owned. This forecloses a class of thermal tuning and explains why fan behavior can only change via firmware. Combined with 2301: users are exposed to firmware thermal-policy regressions with no local recourse. Clock ceilings become the only user-controlled thermal lever — validating the gpu target design again.
