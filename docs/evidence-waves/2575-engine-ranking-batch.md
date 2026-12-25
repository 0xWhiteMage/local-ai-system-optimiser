# Wave: entry 2575 (2026-12-25)

## 2575. engine ranking inverts across batch sizes: tensorrt llm leads vllm 19.8 percent at batch one but only 1.7 percent at batch 64 — continuous batching narrows the gap — empirical comparison — https://doi.org/10.66372/jger.v4i1.12
- Grade: A- (controlled measurement)
- Bucket: inference-architecture. Direct measurement that engine selection is concurrency dependent: the best engine at interactive batch one is nearly irrelevant at serving batch 64. vllm's paged kv and iteration scheduling close the gap precisely where serving operates. Engine benchmarks published at one batch size mislead for other operating points — replication of the measurement-context-dependence evidence in engine selection.
