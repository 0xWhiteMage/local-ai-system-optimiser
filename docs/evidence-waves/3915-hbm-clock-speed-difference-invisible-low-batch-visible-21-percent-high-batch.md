# Wave: entry 3915 (2026-12-26)

## 3915. hbm clock speed effects are invisible at low batch sizes but grow to 21 percent throughput difference at large batches: memory bandwidth matters only when compute demand requires it — measurement — https://assets.micron.com/adobe/assets/urn:aaid:aem:c71563a1-3408-4bac-9262-145f3fddd82e/renditions/original/as/llm-inference-engineering-report.pdf

- Grade: A- (vendor measurement)
- Bucket: serving. The bandwidth-sensitivity batch interaction measured: batch-1 decode does not saturate even reduced memory clocks while batched serving exposes the full bandwidth difference — memory clock interventions matter for serving farms but little for single-stream users. Memory frequency tuning is batch-shape-dependent. Hardware bandwidth is a batch-dependent constraint.
