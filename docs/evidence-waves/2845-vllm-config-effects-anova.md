# Wave: entry 2845 (2026-12-26)

## 2845. vllm configuration effects measured with anova: attention and prefix caching dominate energy and latency significance while chunked prefill rarely matters — interactions inconsistent across models and tasks — factorial measurement — https://arxiv.org/abs/2607.09172

- Grade: A- (peer-reviewed factorial measurement)
- Bucket: serving. The configuration-effect hierarchy measured statistically: attention implementation and prefix caching dominate the variance; chunked prefill matters only on long-prompt workloads. Interaction effects are model-and-task-specific — configuration tuning guides cannot transfer across models because the significant interactions themselves differ. The scientific standard for serving configuration: factorial designs with significance testing, not one-at-a-time folklore.
