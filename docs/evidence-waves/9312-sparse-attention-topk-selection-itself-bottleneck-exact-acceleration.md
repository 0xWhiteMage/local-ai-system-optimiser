# Wave: entry 9312 (2026-12-26)

## 9312. Sparse attention hidden cost: exact top-K token selection itself becomes a bottleneck — radix selection scans each score row repeatedly; exploiting temporal correlation between decoding steps gives 4.98-6.10x geometric-mean speedups over same-GPU radix across five GPU generations, so sparse attention end-to-end speed depends on selection machinery not just attention math. https://arxiv.org/abs/2612.38217

- Grade: A-
- Bucket: measurement
