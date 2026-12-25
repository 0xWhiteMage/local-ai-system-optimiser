# Wave: entry 1878 (2026-12-25)

## 1878. the 36-hour aging campaign quantified per engine: vllm leaks 1.8 kb/h private memory, naive pytorch 31, triton-wrapped vllm 157 — wrappers leak more than engines — unc charlotte measurement — https://arxiv.org/html/2606.11916
- Grade: A- (controlled long-running measurement)
- Bucket: serving-reliability. The leak ordering is the surprise: the production wrapper is the worst offender, the naive baseline middling, the raw engine cleanest — 87x spread. Over 30 days triton-vllm accumulates 113MB. Slow roughly-linear growth in process-private pages means restarts must be scheduled by deployment shape, not engine alone: wrapping changes the aging rate. Client-side metrics can look stable while memory accumulates — monitoring must watch process memory directly.
