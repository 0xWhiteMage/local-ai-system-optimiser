# Wave: entry 3021 (2026-12-26)

## 3021. mlx batching implementation dropped gpu utilization 98 to 30 percent even at batch size 1 on m3 ultra: the python control loop cannot feed fast silicon — queue management costs more than a token — upstream incident — https://github.com/ml-explore/mlx-lm/pull/626

- Grade: A- (upstream incident documentation)
- Bucket: apple-silicon. The host-language ceiling measured: on the fastest apple silicon a python control loop costs more per iteration than the gpu costs per token — better hardware makes the framework bottleneck worse not better. Batching infrastructure written in python inverts its purpose at batch 1. Engine implementation language is a throughput decision on fast hardware.
