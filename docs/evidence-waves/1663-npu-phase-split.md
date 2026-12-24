# Wave: entry 1663 (2026-12-24)

## 1663. npu prefill versus gpu decode: accelerator superiority is phase-dependent — npu 4x prefill speedup but gpu 22x decode speedup, hybrid beats either alone with 93 percent energy-delay improvement — heterogeneous edge measurement — https://doi.org/10.1109/hpec67600.2025.11196674
- Grade: A- (peer-reviewed measurement)
- Bucket: accelerators. The heterogeneous-compute answer is phase-split: NPUs win prefill energy-efficiency, GPUs dominate decode throughput — neither dominates both phases, and hybrid deployment improves energy-delay product 93% over CPU-only. Accelerator selection guides that pick one device per model are wrong by construction; the correct unit of assignment is the inference phase.
