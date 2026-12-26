# Wave: entry 4522 (2026-12-26)

## 4522. speculative decoding speedup decreases from 1.73x to 1.21x as batch size increases from 1 to 128 on production vllm making speculation benefit batch-dependent and inverted at scale — measurement — https://arxiv.org/abs/2601.11580

- Grade: A- (systematic production measurement, MLSys)
- Bucket: serving. The speculation inversion production-validated: benefit evaporates with batch making speculation useful only for single-stream not serving — speculation inverts. 1.73x to 1.21x. Batch kills benefit.
