# Wave: entry 1257 (2026-12-24)

## 1257. the parking tax mechanism is clock pinning: cuda context raises sm clocks from 210-345 mhz idle to 1410-2520 mhz while vram allocation adds nothing — parking tax dose-response — https://arxiv.org/html/2605.23918
- Grade: A- (controlled dose-response across four architectures)
- Bucket: idle-power. Why the CUDA context costs power: SM clocks pin at 1410-2520 MHz versus 120-345 MHz bare idle — H100 71.8W jumps to 121.7W with context — while actual VRAM allocation adds less than a watt across all tested sizes. The tax is frequency retention, not memory: DRAM physics correctly predicts beta approximately zero for capacity. Power waste scales with clock inertia, not model size.
