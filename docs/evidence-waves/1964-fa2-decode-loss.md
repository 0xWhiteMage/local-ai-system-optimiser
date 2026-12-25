# Wave: entry 1964 (2026-12-25)

## 1964. flashattention-2 is slower than sdpa at batch-1 decode on h100: launch overhead dominates when per-step attention work is small — kernel choice is workload-phase-dependent — controlled mechanism test — https://arxiv.org/html/2605.30571
- Grade: A (controlled measurement)
- Bucket: cuda-runtime. Attention-kernel inversion replicated with mechanism: fa2 wins prefill compute but loses batch-1 decode because the work per step is too small to amortize its launch and selection overhead — 0.71x versus sdpa. Kernel superiority is phase-dependent even within one model on one gpu. Benchmarks that test only prefill or only decode miss the inversion; engine kernel-selection logic is a first-order performance variable.
