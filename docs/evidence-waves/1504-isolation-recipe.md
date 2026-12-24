# Wave: entry 1504 (2026-12-24)

## 1504. cpu isolation reduces os noise four orders of magnitude: 0.5484 percent to 0.00001 percent with the full isolation recipe — preempt-rt noise measurement — https://doi.org/10.1109/tc.2022.3187351
- Grade: A (peer-reviewed controlled measurement)
- Bucket: os-noise. The isolation recipe works spectacularly at kernel scale: housekeeping CPUs + nohz_full + RCU-offload + IRQ-relocation reduces measured OS noise from 0.5484% to 0.00001% — four orders of magnitude, with CPU isolation itself the dominant factor. Jitter on Linux is nearly eliminable when you can dedicate cores — but the recipe requires sacrificing cores to housekeeping, a capacity trade.
