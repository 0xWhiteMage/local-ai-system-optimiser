# Wave: entry 2713 (2026-12-26)

## 2713. where do the joules go: inference energy diagnosed at steady state with saturated batch — zeus measurement on h100 and b200 production serving stack — methodology — https://arxiv.org/html/2601.22076v2

- Grade: A- (peer-reviewed measurement methodology)
- Bucket: energy. The correct energy-measurement shape: per-token energy only means anything at steady state with saturated batch — startup transients and partial batches contaminate naive division. Diffusion and autoregressive workloads need different attribution. The production-grade stack requirement matters: engine efficiency is part of the measurement, so energy numbers transfer only with the serving stack named.
