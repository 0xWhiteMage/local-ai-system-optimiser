# Wave: entry 2583 (2026-12-25)

## 2583. cachedattention multi turn hit rates 71-90 percent reduce ttft up to 87 percent and speed prefill throughput up to 7.8x — model dependent kv size determines capacity — measurement — https://arxiv.org/html/2403.19708v3
- Grade: A- (controlled measurement)
- Bucket: inference-architecture. The hierarchical cache benefit quantified per model: kv size per token varies 20x across architectures (2.5mb llama65b versus 0.12mb falcon gqa) — cache capacity in sessions varies accordingly. Attention architecture determines cache economics: gqa models cache far more sessions in the same memory. Architecture selection interacts with cache strategy.
