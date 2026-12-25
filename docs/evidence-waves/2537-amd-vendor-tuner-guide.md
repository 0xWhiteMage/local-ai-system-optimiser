# Wave: entry 2537 (2026-12-25)

## 2537. amd publishes official apu memory tuner guide: small vram plus large gtt is the right default for ai workloads because vram and shared ram are the same dram at the same speed — vendor published operational guidance — https://github.com/amd/skills/blob/main/staging/apu-memory-tuner/SKILL.md
- Grade: A+ (vendor-published operational guidance)
- Bucket: amd-memory. The strongest possible validation of the amdmem design: amd's own published guide recommends exactly what the target implements — small carve-out, large gtt — with the same mechanism reasoning (same dram, same speed). The vendor's recommended default configuration IS the project's recommended opt-in. This closes the evidence loop completely: vendor documentation, vendor engineering support, and independent measurement all align. amdmem's recommended standing is as solid as anything in the pipeline can be.
