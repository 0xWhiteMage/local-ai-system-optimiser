# Wave: entry 4959 (2026-12-26)

## 4959. vllm pipeline parallelism exhibits unexpectedly high gpu idle time from pipeline bubbles caused by imbalanced prefill decode stage times making pp utilization-latency-limited — measurement — https://dl.acm.org/doi/full/10.1145/3786335.3813165

- Grade: A- (peer-reviewed measurement)
- Bucket: serving-evidence. The pipeline bubble tax: imbalanced stages create idle gpu time making pipeline parallelism efficiency stage-balance-dependent — bubbles real. continuous batching partial fix.
