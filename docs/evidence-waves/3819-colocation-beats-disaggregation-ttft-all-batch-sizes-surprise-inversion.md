# Wave: entry 3819 (2026-12-26)

## 3819. colocated serving on two gpus beats prefill-decode disaggregation for ttft at every batch size because halved batches reduce computation more than interference costs: disaggregation does not guarantee performance gains — measurement — https://arxiv.org/pdf/2601.08833

- Grade: A- (controlled measurement)
- Bucket: serving. A disaggregation inversion documented: under equal gpu resources the colocated baseline wins because interference costs less than the parallelism benefit of splitting batches — architecture choice is resource-count-dependent not principled. Disaggregation benefits are conditional not universal. The production-validated architecture has a break-even boundary.
