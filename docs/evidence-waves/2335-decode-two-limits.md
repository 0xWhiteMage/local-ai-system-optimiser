# Wave: entry 2335 (2026-12-25)

## 2335. decode arithmetic intensity has two limits: short-context grows with batch, long-context pinned by gqa group factor and kv precision — batch cancels exactly — algebraic analysis — https://arxiv.org/html/2609.30854
- Grade: A- (rigorous algebraic analysis)
- Bucket: inference-architecture. The decode economics closed-formed: at short context batching helps because weights amortize; at long context kv traffic dominates per-sequence and batching stops helping. The crossover is computable per model. Explains why concurrency benefits collapse at long context — serving capacity is context-length-dependent, not constant. Quantizes the benefit structure of gqa and kv quantization architecturally.
