# Wave: entry 4461 (2026-12-26)

## 4461. vllm requires static preallocation of all available gpu memory for kv cache page table preventing use for activations or additional instances in multi-instance scenarios — analysis — https://arxiv.org/pdf/2407.15309v1.pdf

- Grade: B+ (controlled analysis)
- Bucket: serving. The preallocation cost documented: static memory reservation converts fragmentation into reserved waste making single-instance optimization a multi-instance liability — preallocation is waste. Static is inflexible. Multi-instance suffers.
