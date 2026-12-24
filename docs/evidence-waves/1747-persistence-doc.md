# Wave: entry 1747 (2026-12-24)

## 1747. nvidia vendor documentation: gpu driver deinitialization loses non-persistent state and incurs 1-3 second ecc scrubbing startup cost per gpu — persistence mode exists for exactly this — official docs — https://docs.nvidia.com/deploy/driver-persistence/latest/overview.html
- Grade: A- (vendor documentation)
- Bucket: gpu-power. Vendor confirmation of the startup-cost structure: driver state is non-persistent by default on headless Linux, each application pays ECC-scrubbing startup, and persistence mode trades idle power for state continuity. The power-versus-latency trade-off is vendor-documented rather than folklore — one of the few tuning behaviours with first-party evidence.
