# Wave: entry 9822 (2026-12-26)

## 9822. Cross-layer KV-cache compression measurement on LongBench across three models: shared per-block latent vectors retain 97.7% of average score at 27x compression and 96.9% at 47x — with Llama-3.1-8B and Mistral-7B keeping at least as much score at 47x as the strongest prior method at 20x — BUT generation becomes 1.6 to 2.3 times slower and multi-document search loses 3 to 14 points of accuracy at 30x. The memory-latency trade is explicit and steep: compression ratios that look free on aggregate benchmarks cost real decode speed and concentrate their accuracy loss in exactly the multi-document retrieval tasks the compression exists to enable. Retention-of-score is not retention-of-usefulness: the benchmark average hides where the damage lives, and the latency penalty is paid on every token. Compression evidence must report the latency side of the trade, not just the memory side. https://arxiv.org/abs/2612.15818

- Grade: A-
- Bucket: quantization-compression
