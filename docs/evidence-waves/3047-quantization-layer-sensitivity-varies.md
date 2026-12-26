# Wave: entry 3047 (2026-12-26)

## 3047. layer sensitivity to quantization varies within a model: protecting the most sensitive layers with higher bit budgets improves accuracy at the same average bits — measurement — https://arxiv.org/html/2503.06518

- Grade: A- (peer-reviewed measurement)
- Bucket: quantization. The uniform-quantization inefficiency formalized: bits are not equally valuable across layers, so equal allocation wastes accuracy — mixed precision dominates at fixed total bytes. Complicates the byte-reduction model slightly: bytes-per-token reductions have accuracy costs that depend on where bytes are cut, not just how many. Quantization quality is an allocation problem, not just a depth choice.
