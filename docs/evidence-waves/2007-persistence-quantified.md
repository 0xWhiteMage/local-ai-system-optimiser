# Wave: entry 2007 (2026-12-25)

## 2007. persistence mode quantified end-to-end: model-restore latency 21.63s versus 6.84s — gpu re-initialization costs about 2 seconds per query on an idle gpu — production platform measurement — https://research.nodus-compute.ai/papers/several-models-per-gpu.pdf
- Grade: A- (controlled production-platform measurement)
- Bucket: gpu-lifecycle. The persistence-mode tax measured in a real serving path: without it every interaction with an idle gpu re-pays initialization, compounding across any periodic workload. With it, snapshot-restored models answer 12.1x faster than cold starts. Directly quantifies what the vendor documentation describes qualitatively — for inference hosts that idle between bursts, persistence mode is the difference between paying init cost once per boot versus once per request burst.
