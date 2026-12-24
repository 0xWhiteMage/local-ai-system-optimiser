# Wave: entry 1137 (2026-12-24)

## 1137. software-defined core labeling: performance cores with idle disabled plus efficiency cores with idle enabled beats both uniform policies — IEEE — https://ieeexplore.ieee.org/document/11143209/
- Grade: A (peer-reviewed, vRAN production-grade evaluation)
- Bucket: idle-power. Instead of a machine-wide idle policy, label cores: latency-critical tasks run on cores with CPU idle disabled, best-effort on cores with idle enabled — avoids latency violations of uniform-enable while beating the power of uniform-disable. Validates heterogeneous per-core policy over global toggles, though the mechanism requires scheduler support beyond simple sysctls.
