# Wave: entry 5806 (2026-12-26)

## 5806. all five rocm memory reporting apis return only the 15.49 gib vram aperture instead of 88 gib accessible unified memory on strix halo causing spurious ooms across pytorch vllm and llama cpp making capacity detection structurally broken upstream — upstream bug documented — https://github.com/ROCm/hip/issues/3892

- Grade: B+ (upstream bug documentation)
- Bucket: amd-evidence. Memory reporting structurally broken: every hip api underreports capacity 6x on strix halo causing false ooms across all frameworks making rocm capacity detection unreliable upstream — detection design implication direct.
