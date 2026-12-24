# Wave: entry 1131 (2026-12-24)

## 1131. basert: decode is M=1 GEMV streaming weights; a tensor core cannot accelerate a phase waiting on memory — arxiv 2607.19438 — https://arxiv.org/html/2607.19438v1
- Grade: A (peer-reviewed, 15 model configurations, controlled baselines)
- Bucket: decode-prefill-asymmetry. The cleanest academic articulation of the decode wall: decode multiplies a single activation vector against weights, streaming the entire weight set for a handful of arithmetic operations per byte — arithmetic intensity cannot grow, so matrix engines sit idle. This is the theoretical grounding for why decode tuning is memory-system tuning and nothing else.
