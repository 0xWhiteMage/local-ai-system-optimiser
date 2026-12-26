# Wave: entry 3327 (2026-12-26)

## 3327. cuda context initialization alone costs 500-800ms in serverless cold starts independent of model size: pre-initialized container pools exist because the cost is unavoidable — measurement — https://doi.org/10.1145/3795154.3795363

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The cuda-init floor quantified: before weights move or kernels compile the driver runtime costs nearly a second per instance. Autoscaling and multi-tenant systems pay this per cold start. Explains part of the engine-init evidence: startup cost is layered — driver init then weight loading then compilation — and each layer has its own floor.
