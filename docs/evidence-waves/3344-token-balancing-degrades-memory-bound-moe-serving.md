# Wave: entry 3344 (2026-12-26)

## 3344. balancing tokens per gpu increases activated expert replicas and degrades memory-bound moe serving: runtime scales with expert weight traffic not token count — measurement — https://arxiv.org/html/2512.09277

- Grade: A- (peer-reviewed measurement)
- Bucket: moe-serving. The load-balancing inversion documented: the standard optimization objective is wrong for the memory-bound regime — spreading tokens evenly spreads expert activations, multiplying memory traffic. Correct objective is minimizing activated experts. Another universal-intuition failure: what balances compute unbalances memory.
