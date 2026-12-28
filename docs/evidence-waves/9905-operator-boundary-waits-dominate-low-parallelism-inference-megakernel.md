# Wave: entry 9905 (2026-12-26)

## 9905. CueKernel persistent-megakernel measurement on H100 for interactive world models: causal video generation processes few new latent tokens per denoising pass, so individual operators expose little parallelism and WAITS AT OPERATOR BOUNDARIES become significant — the launch-and-sync overhead structure, not arithmetic, binds latency. Planning the whole pass ahead of time as one persistent kernel, deferring normalization scaling to consuming projections and overlapping frame conditioning with independent tasks, speeds denoising and cache updates 1.30-1.37x. Low-parallelism inference is latency-bound by boundaries: when per-operator work is small, the cost of operator separation exceeds the cost of computation, so fusion granularity determines achievable latency more than kernel quality. Interactive small-workload inference — the consumer-AI regime — is exactly where boundary overhead dominates, and conventional per-operator execution leaves a third of achievable performance unrealized. https://arxiv.org/abs/2612.30404

- Grade: A-
- Bucket: measurement-validity
