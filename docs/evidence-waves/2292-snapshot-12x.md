# Wave: entry 2292 (2026-12-25)

## 2292. gpu snapshot restore is 12.1x faster than cold start: 6.84 vs 82.7 seconds — one gpu can time-share multiple models with correctness preserved — measured — https://research.nodus-compute.ai/papers/several-models-per-gpu.pdf
- Grade: B+ (single-operator measurement)
- Bucket: nvidia. The cold-start elimination frontier: criu+cuda-checkpoint snapshots make model swapping fast enough for multi-model time-sharing. Relevant to local serving: cold starts dominate occasional-use latency, and snapshot techniques are maturing. Not yet os-level actionable but a fast-moving capability to watch.
