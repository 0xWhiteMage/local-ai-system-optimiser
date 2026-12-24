# Wave: entry 1400 (2026-12-24)

## 1400. cuda context creation alone raises gpu idle power 26-67 watts across four architectures: sm clocks jump from hundreds to ~2000mhz with zero workload — parking tax controlled measurement — https://arxiv.org/abs/2605.23918
- Grade: A (controlled dose-response across H100/A100/L40S/B200)
- Bucket: idle-power. The parking tax mechanism isolated: merely creating a CUDA context — no tensors, no kernels — raises idle power 26-67W per GPU because SM clocks jump from idle hundreds of MHz to near-maximum (345→1980 on H100) the moment a context exists. VRAM allocation adds nothing measurable beyond that (slope ~0 across 0-64GB as DRAM physics predicts). The idle cost of a serving engine is the context's clock behavior, not the model weights.
