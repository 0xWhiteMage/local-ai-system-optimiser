# Wave: entry 1479 (2026-12-24)

## 1479. gpu initialization costs 1-3 seconds per gpu from ecc scrubbing: deinitialized gpus lose non-persistent state — vendor persistence documentation — https://docs.nvidia.com/deploy/driver-persistence/latest/overview.html
- Grade: A (vendor-official documentation)
- Bucket: gpu-mechanics. NVIDIA documents the init cost: driver deinitialization between applications means every cold start pays 1-3 seconds per GPU in ECC scrubbing, and non-persistent driver state (clocks, power settings) reverts to defaults on reinit. Persistence mode trades idle power for startup latency and state retention — the mechanism behind part of the frequency-retention idle cost: the driver staying loaded IS the state staying applied.
