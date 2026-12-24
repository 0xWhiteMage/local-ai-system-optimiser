# Wave: entry 1321 (2026-12-24)

## 1321. speculative decoding benchmarked on random tokens overstates throughput 23 percent; optimal draft length shifts from long to 1 as batch grows — speed-bench — https://arxiv.org/html/2604.09557v2
- Grade: A- (systematic benchmark with throughput-latency pareto construction)
- Bucket: speculative-decoding. Two measured traps: synthetic random-token benchmarks overestimate speculative-decoding throughput by 23% (random inputs inflate acceptance rates AND fail to trigger realistic MoE routing), and the optimal draft length is batch-size-dependent — long drafts win memory-bound at low batch, DL=1 wins compute-bound at high batch. Fixed speculative configurations are wrong somewhere always.
