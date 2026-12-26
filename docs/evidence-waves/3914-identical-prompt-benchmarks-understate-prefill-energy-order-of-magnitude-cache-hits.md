# Wave: entry 3914 (2026-12-26)

## 3914. repeated identical prompts in benchmarks turn post-warmup prefill into kv cache hits understating prefill energy by more than an order of magnitude: benchmark prompt design is a validity variable — measurement — https://arxiv.org/html/2605.11999v2

- Grade: A- (controlled measurement)
- Bucket: measurement. A benchmark methodology trap documented: most inference benchmarks reuse prompts so prefix caching silently eliminates the prefill being measured — prefill energy and latency numbers in the literature are systematically understated. Measurement design determines conclusions. Benchmark validity requires distinct prompts.
