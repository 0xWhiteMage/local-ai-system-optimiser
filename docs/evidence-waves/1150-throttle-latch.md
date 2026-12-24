# Wave: entry 1150 (2026-12-24)

## 1150. thermal throttling is reactive and staged: frequencies recover only after restart on jetson — ThermE arxiv — https://arxiv.org/abs/2610.00267
- Grade: A (peer-reviewed, thermostatic-chamber controlled, 150-minute continuous runs)
- Bucket: thermal-hysteresis. Jetson AGX Orin sustained inference: first GPU reduction at 22 minutes/98.56°C, staged CPU+GPU reductions follow, TTFT reaches 2.43x baseline — and frequencies recover only after restarting the testbed. Cross-platform corroboration of throttle-latch persistence: thermal events can degrade a machine until reboot, invisible in before/after comparisons unless controlled.
