# Wave: entry 9347 (2026-12-26)

## 9347. Lookup-table kernels for low-bit inference optimize the wrong cost: on Apple M1 a 4-bit multiply kernel reading more than twice the weight bytes beats the best batched LUT kernel on every weight shape — a table read is a cache load, and the real limit is where results are summed; narrow partial sums spill out of L1 at real layer sizes needing a separate widening pass. Bit-width reduction alone does not determine kernel speed. https://arxiv.org/abs/2612.08817

- Grade: A
- Bucket: quantization
