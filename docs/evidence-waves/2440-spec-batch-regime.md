# Wave: entry 2440 (2026-12-25)

## 2440. speculative decoding transitions from memory bound to compute bound as batch grows: eagle2 degrades beyond batch 32, dynamic topk sustains — scaling law measurement — https://arxiv.org/abs/2505.07858
- Grade: A- (measurement with scaling-law formalization)
- Bucket: inference-architecture. The batch-size regime boundary mechanized: verification parallelism raises arithmetic intensity with batch, crossing into compute-bound where speculation stops paying. The batch-1-technique evidence now has scaling-law formalization: speculative decoding's window is memory-bound low-batch serving, mathematically. Dynamic adjustment extends the window but the regime boundary is fundamental.
