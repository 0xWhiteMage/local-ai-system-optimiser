# Wave: entry 3236 (2026-12-26)

## 3236. a light prefill co-batched with heavy prefills suffers more than 10x latency slowdown: continuous batching makes latency batch-composition-dependent not request-dependent — measurement — https://acm-stag.literatumonline.com/doi/10.1145/3732941

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The batching interference quantified: individual request latency is determined by what else is in the batch — interactive requests inherit the cost of batch neighbors. Serving latency claims without batch-composition context are meaningless. Explains production latency variance with constant traffic: the mix shifted, not the load.
