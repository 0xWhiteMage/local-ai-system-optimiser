# Wave: entry 2925 (2026-12-26)

## 2925. batched multi-token prediction is 1.7-1.9 percent slower than autoregressive at two requests and 12.1-20.4 percent slower at three or four: speculative techniques invert sign under concurrency — measurement — https://arxiv.org/abs/2609.17475

- Grade: B+ (controlled measurement)
- Bucket: serving. Another replication of the speculative-concurrency inversion: mtp drafting pays for itself only as a singleton — batching it adds overhead the saved steps cannot repay. Speculative decoding is a single-user technology, convergent with the batch-size decay evidence. Serving design should treat it as a latency feature for idle systems, not a throughput feature.
