# Wave: entry 3274 (2026-12-26)

## 3274. flashattention is io-optimal for all cache sizes above head-dimension squared: a matching lower bound proves no exact attention algorithm can use fewer memory accesses — proof — https://proceedings.mlr.press/v235/saha24a.html

- Grade: A (peer-reviewed proof)
- Bucket: attention. The algorithmic ceiling for attention documented: io complexity not compute is the true bottleneck and flashattention already sits at the lower bound — further attention speedups cannot come from better memory access patterns within exact attention. Approximation or architecture change are the only remaining levers. Closes the search space for one class of optimization.
