# Wave: entry 1826 (2026-12-25)

## 1826. kv cache is the new memory wall: production serving operates far above the fixed point where weight and kv bytes balance, so cache quantization raises the decode floor — serving arithmetic intensity analysis — https://arxiv.org/html/2609.30854
- Grade: A- (formal analysis + production framing)
- Bucket: memory-management. Formal resolution of when kv quantization pays: the crossover batch where weight traffic equals kv traffic is computable, and production batches operate beyond it — deep in the regime where the cache dominates memory traffic. Cache quantization raises the bandwidth floor rather than trading quality for capacity alone. Explains why int4-kv measurements win more at production concurrency than at batch 1.
