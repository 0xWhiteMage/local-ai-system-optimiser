# Wave: entry 1182 (2026-12-24)

## 1182. two-spark tensor parallelism median 1.59x peak throughput versus pipeline 1.39x; tp halves unloaded inter-token latency — arxiv gb10 cluster benchmark — https://arxiv.org/abs/2611.20289
- Grade: A (controlled, 17 checkpoints, 3 independent launches per configuration, Welch-interval statistics)
- Bucket: gb10-clustering. Definitive two-Spark parallel strategy comparison: TP=2 beats PP=2 in 93 of 96 matched comparisons — median 1.59x peak throughput versus 1.39x — and reduces unloaded inter-token latency to 0.52-0.73x of one Spark where PP provides little reduction. But replication beats TP at high concurrency for models fitting on one node, and one Spark uses less energy per output token. Parallelism choice is concurrency-dependent.
