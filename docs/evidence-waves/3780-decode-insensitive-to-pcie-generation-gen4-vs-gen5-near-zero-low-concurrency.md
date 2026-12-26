# Wave: entry 3780 (2026-12-26)

## 3780. decode throughput differs less than 1.4 percent between pcie gen4 and gen5 hosts at low concurrency and only 8.5 percent at concurrency 64: resident decode does not cross the link — measurement — https://puretensor.ai/papers/PT-R-2026-033_Decode_Does_Not_See_The_Platform_v1.0.pdf

- Grade: B+ (controlled cross-platform measurement)
- Bucket: pcie-power. Direct evidence on pcie bandwidth relevance for inference: once model and kv cache are gpu-resident the link carries only tokens so generation width barely matters — prefill shows larger sensitivity at 11.6 percent. Platform upgrades for decode-heavy inference are wasted investment. Pcie power management risk-benefit is workload-shaped confirming experimental placement.
