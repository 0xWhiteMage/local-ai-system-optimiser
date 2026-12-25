# Wave: entry 1761 (2026-12-25)

## 1761. dgx spark shutdown-under-load diagnosis: 8-unit fleet, full telemetry streamed off-box because the machine dies — acpi zones, psi, clock-event reasons at 250ms — petronella measurement — https://petronellatech.com/blog/dgx-spark-shutdown-under-load-our-8-unit-gb10-diagnosis/
- Grade: B+ (production incident measurement on target hardware)
- Bucket: gb10-reliability. The GB10 power-loss failure mode documented with proper telemetry: sustained maximum-context NVFP4 serving can kill the unit entirely, and diagnosis requires streaming telemetry off-box because local logs die with the machine. The workload wasn't reduced — methodology note for the whole fleet-tuning space: reproduce at full configuration or you learn nothing.
