# Wave: entry 4739 (2026-12-26)

## 4739. w4a16 quantization is most cost-efficient for synchronous serving while w8a8 dominates asynchronous continuous batching making the optimal quantization format deployment-mode-dependent not model-dependent — measurement — https://aclanthology.org/2025.acl-long.1304.pdf

- Grade: A- (peer-reviewed measurement, 500k evaluations)
- Bucket: serving. The quantization deployment split: the best format flips with serving mode because batching changes the memory-compute balance making quantization advice impossible without deployment context — mode-dependent. no single winner. advisory-only validated.
