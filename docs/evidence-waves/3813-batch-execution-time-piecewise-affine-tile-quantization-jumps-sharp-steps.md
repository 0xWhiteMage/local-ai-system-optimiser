# Wave: entry 3813 (2026-12-26)

## 3813. batch execution time is piecewise-affine in batch size with sharp jumps at specific sizes caused by gpu tile quantization: throughput gains do not scale smoothly so batch size choices hit discrete steps — measurement — https://arxiv.org/abs/2612.08824

- Grade: B+ (controlled measurement)
- Bucket: serving. The batching arithmetic documented: hybrid batches cost different marginal rates for prefill versus decode tokens and execution time jumps discontinuously at tile boundaries — capacity planning with linear models is wrong. The batch composition effect means scheduling choices change execution cost not just queuing order. Serving is stepwise not smooth.
