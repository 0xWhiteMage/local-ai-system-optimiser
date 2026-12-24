# Wave: entry 1603 (2026-12-24)

## 1603. mobile llm dvfs needs joint cpu-gpu-memory coordination: pinning frequencies enables controlled measurement that default governors make impossible — core study — https://qiangxu1996.github.io/assets/pdf/Zhang2026_COREMobileDVFS.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: measurement. Energy-optimal inference frequencies are a three-way CPU/GPU/memory-interaction problem, not per-component tuning. Measurement methodology note: the researchers pinned min=max frequency precisely because default governors make controlled comparison impossible — frequency variance is measurement noise. Any benchmark run without clock policy documentation is measuring governor behavior as much as system performance.
