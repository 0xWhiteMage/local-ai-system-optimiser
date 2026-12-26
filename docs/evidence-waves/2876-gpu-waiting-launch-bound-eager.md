# Wave: entry 2876 (2026-12-26)

## 2876. gpu busy only 18-22 percent during eager decode: step time 4-5x the bandwidth floor because cpu launches 1000-1350 small kernels serially — batch 32 costs only 20 percent more time for 26x throughput — kernel count not os determines decode — instrumented measurement — https://aadityakumawat.me/notes/gpu-waiting-not-working/

- Grade: B+ (instrumented measurement)
- Bucket: decode-physics. The launch-bound anatomy measured directly: eager execution leaves the gpu idle four-fifths of each step waiting for kernel launches — the batch-is-almost-free tell proves fixed-cost dominance. Author's honest negative: blamed windows first, measurements showed os differences overlapped run-to-run spread while pytorch build differences changed kernel counts 30 percent. Software structure, not os, determines eager decode speed.
