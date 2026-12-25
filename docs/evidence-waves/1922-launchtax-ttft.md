# Wave: entry 1922 (2026-12-25)

## 1922. jit plus cuda graphs hybrid cuts ttft up to 5.9x versus pytorch eager and tail decode latency 43.5 percent: kernel launch overhead compounds at batch-1 — h100 measurement — https://arxiv.org/html/2604.23467
- Grade: B+ (controlled measurement, custom runtime)
- Bucket: cuda-runtime. The launch-tax magnitude at batch-1 quantified from the other side: eliminating cpu-side overhead is worth more than most kernel optimizations at small batch. Tensorrt's own numbers degrade with prompt length in this measurement (16 to 88ms) while the hybrid stays flat — engine-internal overheads differ by an order of magnitude. More evidence that engine implementation dominates hardware for latency-sensitive serving.
