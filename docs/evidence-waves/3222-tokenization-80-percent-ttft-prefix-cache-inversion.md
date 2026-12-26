# Wave: entry 3222 (2026-12-26)

## 3222. tokenization accounts for up to 80 percent of ttft in long-sequence batched serving: prefix caching makes gpu prefill compute only the delta while the cpu still tokenizes the full context — measurement — https://arxiv.org/html/2603.22774

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The prefix-cache inversion quantified: caching shifts the bottleneck to the un-cached portion — the stateless api forces full re-tokenization every request while the gpu skips computation. Cpu provisioning becomes the ttft determinant exactly in agentic workloads where prefix caching matters most. Explains why cpu-starved serving configurations time out despite idle gpus: the work moved.
