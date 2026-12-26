# Wave: entry 5511 (2026-12-26)

## 5511. w4a16 is most cost efficient for synchronous single stream setups while w8a8 dominates asynchronous continuous batching making optimal quantization format serving mode dependent not universal — 500000 evaluation study — https://arxiv.org/html/2411.02355v2

- Grade: A- (controlled measurement, 500K evaluations)
- Bucket: quantization-evidence. The quantization format split: weight only int4 wins single stream while fp8 int8 weights and activations win batched serving making format choice deployment dependent — measured across 500000 evaluations.
