# Wave: entry 2009 (2026-12-25)

## 2009. gpu dvfs parks at maximum frequency after inference load: idle servers burn peak frequency power indefinitely — measured on rtx 6000 and a100 — https://foci.uw.edu/papers/cal23-gpupower.pdf
- Grade: A- (controlled measurement)
- Bucket: gpu-power. The idle-power trap mechanism: after serving load, dvfs leaves the gpu at its highest frequency state rather than parking down — the inference power floor is structurally high even when idle. Explains part of the idle-servers-consume-60-66-percent evidence. Mitigation is driver-level, not os-level — another evidence point that gpu idle power is a vendor-driver problem users cannot tune away except through clock management.
