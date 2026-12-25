# Wave: entry 1907 (2026-12-25)

## 1907. strix halo 256k-context serving validates gtt tuning path: operator production setup uses amdgpu.gttsize and ttm.pages_limit to expose 124gib — the exact parameters the amdmem target manages — thermal sustain holds -0.08 percent drift over 60 minutes — operator measurement — https://www.tgbyte.de/blog/en/five-llm-engines-on-strix-halo/
- Grade: A- (operator production measurement)
- Bucket: amd-platform. Independent production convergence on the amdmem mechanism: the same ttm/gtt parameters the target manages are what operators actually use to run large models on strix halo, with uma framebuffer at bios minimum so memory stays dynamically available — exactly the amdmem design. Thermal sustain on the platform is stable under continuous load. Cross-system validation of an existing recommended opt-in strengthens its standing further.
