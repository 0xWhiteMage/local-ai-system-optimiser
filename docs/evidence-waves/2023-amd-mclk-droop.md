# Wave: entry 2023 (2026-12-25)

## 2023. amd discrete gpu memory clock also droops under vulkan inference: mclk at 456-772mhz in most samples during generation while rocm holds 1249 — rx 7900 xtx measurement — https://github.com/victoralcazardev/rx7900xtx-local-llm/blob/main/docs/measurements/engines.md
- Grade: B+ (operator measurement with clock telemetry)
- Bucket: amd-platform. Second independent replication of amd memory-clock conservatism — discrete card this time: the vulkan driver path lets memory clocks collapse mid-generation while rocm holds them. Explains vulkan's depth-zero anomaly (slower than 16k depth — impossible under bandwidth-bound logic unless clocks differ). Cross-system replication: the amd power-management conservatism under inference is a platform-wide pattern, not one chip's quirk.
